# Interview Questions : Infosys – Interview Experience 1 (Technical Round)

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

## Questions

1. Tell me about yourself or introduce yourself.
2. What is load balancing, and what are the different types of load balancers in AWS?
3. What does each of the Gateway Load Balancer, Application Load Balancer and Network Load Balancer do, and why are different types used for different applications?
4. What are the benefits and use cases of the different AWS load balancers?
5. What are the pros and cons of using a Network Load Balancer and a Gateway Load Balancer?
6. What is Amazon Elastic Block Store (EBS), and what volume or storage types are available?
7. How many EBS volume types are there, and what kinds of storage types are available?
8. Explain the architecture of Kubernetes. What are the roles of the API server, etcd, kube-proxy, kubelet and scheduler?
9. What are the control-plane components and the worker-node components in Kubernetes?
10. Why do we use Terraform files, modules and local values (locals)?
11. What is the difference between terraform import and terraform refresh, and when would you use each?
12. How do you install Kubernetes on a machine, and what are the prerequisites and resource requirements?
13. Have you worked with Ansible? What is Ansible used for in configuration management?
14. What is an Ansible playbook, and what does it do?
15. How is an Ansible playbook executed?
16. What is AWS Lambda, why is it used, and what purpose does it serve?
17. [Unclear transcript wording] What was meant by the term PPC?
18. What is the difference between a Security Group and a Network ACL (NACL)?
19. How do Security Groups and NACLs differ in statefulness and in the level at which they operate?
20. What is the difference between Terraform and AWS CloudFormation, and when would you use each?
21. What is an Internet Gateway in a VPC? Explain the architecture of a VPC and its traffic flow.
22. How do you check CPU metrics in Linux? Which commands do you use?
23. What is the difference between AWS CloudTrail and Amazon CloudWatch?
24. What is an event rule in the AWS context?
25. What is S3 versioning?
26. What is the difference between an EBS snapshot and an AMI, and when would you use each?
27. What is a Persistent Volume (PV), and what is a Persistent Volume Claim (PVC) in Kubernetes? What is the difference between them?
28. What are HPA and VPA in Kubernetes, and how do they work?
29. In a production environment, which would you use - HPA or VPA - and what triggers their scaling or recommendations?
30. [Unclear transcript wording] What resources are available in EWS?

## Interview Questions Category wise

### 1. Introduction / Profile
1. Tell me about yourself or introduce yourself.

### 2. AWS Load Balancing / Storage
2. What is load balancing, and what are the different types of load balancers in AWS?
3. What does each of the Gateway Load Balancer, Application Load Balancer and Network Load Balancer do, and why are different types used for different applications?
4. What are the benefits and use cases of the different AWS load balancers?
5. What are the pros and cons of using a Network Load Balancer and a Gateway Load Balancer?
6. What is Amazon Elastic Block Store (EBS), and what volume or storage types are available?
7. How many EBS volume types are there, and what kinds of storage types are available?

### 3. Kubernetes Architecture / Storage / Scaling
8. Explain the architecture of Kubernetes. What are the roles of the API server, etcd, kube-proxy, kubelet and scheduler?
9. What are the control-plane components and the worker-node components in Kubernetes?
12. How do you install Kubernetes on a machine, and what are the prerequisites and resource requirements?
27. What is a Persistent Volume (PV), and what is a Persistent Volume Claim (PVC) in Kubernetes? What is the difference between them?
28. What are HPA and VPA in Kubernetes, and how do they work?
29. In a production environment, which would you use - HPA or VPA - and what triggers their scaling or recommendations?

### 4. Terraform / Ansible / AWS Compute
10. Why do we use Terraform files, modules and local values (locals)?
11. What is the difference between terraform import and terraform refresh, and when would you use each?
13. Have you worked with Ansible? What is Ansible used for in configuration management?
14. What is an Ansible playbook, and what does it do?
15. How is an Ansible playbook executed?
16. What is AWS Lambda, why is it used, and what purpose does it serve?
20. What is the difference between Terraform and AWS CloudFormation, and when would you use each?

### 5. AWS Networking / Security / Monitoring / Linux
18. What is the difference between a Security Group and a Network ACL (NACL)?
19. How do Security Groups and NACLs differ in statefulness and in the level at which they operate?
21. What is an Internet Gateway in a VPC? Explain the architecture of a VPC and its traffic flow.
22. How do you check CPU metrics in Linux? Which commands do you use?
23. What is the difference between AWS CloudTrail and Amazon CloudWatch?
24. What is an event rule in the AWS context?
25. What is S3 versioning?
26. What is the difference between an EBS snapshot and an AMI, and when would you use each?

### 6. Transcript Clarifications
17. [Unclear transcript wording] What was meant by the term PPC?
30. [Unclear transcript wording] What resources are available in EWS?

# 🎯 Summary Insight

This technical round covered AWS load balancing and storage, Kubernetes architecture and scaling, Terraform, Ansible, Lambda, AWS networking and monitoring, Linux CPU troubleshooting, and persistent storage. The interviewer tested both definitions and practical selection: which service fits which workload, how traffic moves through a VPC, and how to choose HPA or VPA in production. Two transcript terms (PPC and EWS) are unclear and are deliberately not expanded without confirmation.

# Answers

# 1. Tell me about yourself or introduce yourself.

### Answer

I'm a DevOps Engineer with 5+ years of experience in AWS infrastructure management, enterprise Linux operations and production application delivery. I have been with Tata Consultancy Services (TCS) since April 2021 as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My work includes AWS infrastructure provisioning and operations using EC2, VPC, IAM, S3, EBS, EKS, ECS, Lambda, Route 53, Auto Scaling, load balancing and CloudWatch. I work with Terraform and CloudFormation for infrastructure provisioning; Git, Maven, Jenkins and GitLab CI/CD for build and deployment workflows; Docker, Kubernetes and Helm for application delivery; and CloudWatch, Prometheus, Grafana and Nagios for monitoring. I also use Python and Bash for operational automation and support production incidents, changes and releases with Development and QA teams. I hold RHCSA and Microsoft Azure Fundamentals certifications, and I cleared the AWS Certified Solutions Architect – Associate (SAA-C03) exam on 21 November 2026. My current project is in the banking domain, where secure and reliable delivery is important for customer/account services and transaction workflows. I focus on controlled changes, protection of sensitive data, clear audit trails and service availability.

# 2. What is load balancing, and what are the different types of load balancers in AWS?

### Answer

Load balancing means distributing incoming traffic across multiple servers or targets instead of sending every request to one server.

It helps improve availability, performance and fault tolerance. If one target becomes unhealthy, the load balancer can stop sending traffic to that target.

The main AWS load balancer types are:

1. **Application Load Balancer (ALB):** Works at Layer 7 and handles HTTP and HTTPS traffic.
2. **Network Load Balancer (NLB):** Works at Layer 4 and handles TCP, UDP and TLS traffic.
3. **Gateway Load Balancer (GWLB):** Works at Layer 3 and distributes traffic to virtual network appliances such as firewalls.
4. **Classic Load Balancer (CLB):** An older generation load balancer used by legacy applications.

For new applications, I would normally choose ALB or NLB based on the traffic and application requirements.

# 3. What does each of the Gateway Load Balancer, Application Load Balancer and Network Load Balancer do, and why are different types used for different applications?

### Answer

They are used for different types of traffic.

**Application Load Balancer (ALB)**

- Works at Layer 7.
- Understands HTTP and HTTPS requests.
- Can route traffic based on host name or URL path.
- Example: send /payment requests to the payment service and /account requests to the account service.

**Network Load Balancer (NLB)**

- Works at Layer 4.
- Handles TCP, UDP and TLS connections.
- Designed for high performance and low latency.
- Useful when the application needs static IP addresses or handles non-HTTP traffic.

**Gateway Load Balancer (GWLB)**

- Works at Layer 3.
- Sends network traffic through virtual appliances such as firewalls, intrusion detection or inspection systems.
- Useful when an organization needs centralized network traffic inspection.

We use different types because a web application, a high-performance TCP application and a network security appliance have different traffic and routing requirements.

# 4. What are the benefits and use cases of the different AWS load balancers?

### Answer

- **ALB:** Best for websites, REST APIs and microservices. It supports host-based and path-based routing, so different applications can share one load balancer.
- **NLB:** Best for high-throughput and low-latency TCP or UDP applications. It supports static IP addresses and is useful when the application needs Layer 4 handling.
- **GWLB:** Best for security inspection. It distributes traffic across virtual firewalls and other network appliances.
- **Classic Load Balancer:** Mainly useful for older applications that already depend on it. For new systems, I would normally consider ALB or NLB.

The main benefits are distributing traffic, checking target health, improving availability and helping applications scale.

# 5. What are the pros and cons of using a Network Load Balancer and a Gateway Load Balancer?

### Answer

**Network Load Balancer**

**Advantages:**
- High performance and low latency.
- Supports TCP, UDP and TLS.
- Can use static IP addresses.
- Suitable for applications that need Layer 4 load balancing.

**Limitations:**
- It does not provide ALB-style URL path or host-based HTTP routing.
- It is not designed to inspect application content like a Layer 7 load balancer.
- Application-level routing rules must be handled by another component when needed.

**Gateway Load Balancer**

**Advantages:**
- Distributes traffic across virtual security appliances.
- Helps scale firewall and inspection appliances.
- Provides a central way to inspect network traffic.
- Useful for IDS, IPS and firewall deployments.

**Limitations:**
- It needs compatible virtual appliances.
- The network routing and appliance setup is more complex.
- It adds another traffic-processing layer, which must be planned and monitored.

In simple words, NLB distributes application network traffic, while GWLB sends traffic through security or inspection appliances.

# 6. What is Amazon Elastic Block Store (EBS), and what volume or storage types are available?

### Answer

Amazon EBS is block storage for EC2 instances. We can attach an EBS volume to an EC2 instance and use it like a disk.

It is persistent storage, so the data can remain even when the EC2 instance is stopped. The volume is normally created in the same Availability Zone as the instance to which it is attached.

EBS is commonly used for:

- Operating system disks.
- Application data.
- Database storage.
- File systems that need block-level storage.

EBS offers SSD and HDD volume types based on performance and workload requirements.

# 7. How many EBS volume types are there, and what kinds of storage types are available?

### Answer

AWS groups EBS volumes into five main families:

1. **General Purpose SSD:** gp3, gp2 and newer gp3a adaptive volume option. Used for general workloads such as boot volumes and application disks.
2. **Provisioned IOPS SSD:** io1, io2 and io2a. Used for databases and workloads that need high and predictable IOPS.
3. **Throughput Optimized HDD:** st1. Used for large sequential workloads such as big data processing.
4. **Cold HDD:** sc1. Used for less frequently accessed data where lower cost is important.
5. **Magnetic:** standard. This is a previous-generation option.

For most general-purpose workloads, gp3 is a common choice. For demanding databases, I would evaluate io2 based on required IOPS and latency.

The correct type depends on IOPS, throughput, latency, capacity and cost.

# 8. Explain the architecture of Kubernetes. What are the roles of the API server, etcd, kube-proxy, kubelet and scheduler?

### Answer

A Kubernetes cluster has two main parts: the control plane and worker nodes.

The components work together to manage applications running inside Pods.

- **API Server:** The main entry point of Kubernetes. Users and other components communicate with the cluster through the API Server.
- **etcd:** Stores the cluster's configuration and current state.
- **Scheduler:** Decides which worker node should run a newly created Pod.
- **Kubelet:** Runs on each worker node and makes sure the assigned Pods and containers are running.
- **Kube-proxy:** Maintains network rules on worker nodes so Kubernetes Services can route traffic to Pods.

For example, when I create a Deployment, the request goes to the API Server. The desired state is stored in etcd, the scheduler selects a node, and the kubelet on that node starts the Pod.

# 9. What are the control-plane components and the worker-node components in Kubernetes?

### Answer

**Control-plane components:**

1. API Server – handles Kubernetes API requests.
2. etcd – stores cluster data.
3. Scheduler – selects nodes for new Pods.
4. Controller Manager – runs controllers that keep the actual state aligned with the desired state.
5. Cloud Controller Manager – integrates Kubernetes with the cloud provider when used.

**Worker-node components:**

1. Kubelet – makes sure Pods are running.
2. Kube-proxy – handles Service networking rules, when deployed.
3. Container Runtime – runs the containers, for example containerd.

The control plane manages the cluster, and the worker nodes run the application Pods.

# 10. Why do we use Terraform files, modules and local values (locals)?

### Answer

Terraform configuration is written in .tf files. We use different files to keep the configuration organized.

**Terraform files:**

We can separate resources into files such as main.tf, variables.tf, outputs.tf and provider.tf. Terraform loads the .tf files in the working directory together.

**Modules:**

A module is a reusable group of Terraform resources. For example, I can create one VPC module and reuse it for development, testing and production with different input values.

**Local values:**

Locals are values or expressions that we define once and reuse in the same module. They help avoid repeating the same expression.

For example, I can create a local value for an application name and reuse it in EC2 tags, security group names and other resources.

In simple words, files organize the code, modules help reuse code, and locals help reuse values.

# 11. What is the difference between terraform import and terraform refresh, and when would you use each?

### Answer

They are used for different purposes.

**terraform import:**

It brings an existing AWS resource under Terraform management by adding its details to the Terraform state. For example, if an EC2 instance was created manually, I can import it into the Terraform state.

**terraform refresh:**

It checks the actual infrastructure and updates Terraform state to match what exists in AWS. It does not create or modify the actual AWS resource.

Important: the standalone terraform refresh command is deprecated. The safer current approach is to review the changes using refresh-only mode.

Simple commands:

~~~bash
# Import an existing EC2 instance into Terraform state
terraform import aws_instance.web i-1234567890abcdef0  # Run a Terraform command.

# Review differences between AWS and Terraform state
terraform plan -refresh-only  # Run a Terraform command.

# Update Terraform state after reviewing the changes
terraform apply -refresh-only  # Run a Terraform command.
~~~

So, import is for bringing an existing resource into Terraform state. Refresh-only is for reconciling the state of resources Terraform already manages.

# 12. How do you install Kubernetes on a machine, and what are the prerequisites and resource requirements?

### Answer

For a basic self-managed Kubernetes cluster, I can use kubeadm.

**Prerequisites:**

- Linux machines with compatible operating systems.
- A container runtime such as containerd.
- Network connectivity between all nodes.
- Unique hostnames and machine identifiers.
- Required Kubernetes network ports must be open.
- Swap must be configured according to the Kubernetes version and kubelet setup.
- A CNI network plugin is required for Pod networking.

**Basic installation steps:**

1. Prepare the Linux machines and configure hostnames and networking.
2. Install the container runtime.
3. Install kubeadm, kubelet and kubectl.
4. Run kubeadm init on the control-plane machine.
5. Configure kubectl access for the administrator.
6. Install a CNI plugin for Pod networking.
7. Join worker nodes using the kubeadm join command.
8. Check whether all nodes are Ready.

For kubeadm, the current documentation lists at least 2 GB RAM per machine and at least 2 CPUs for a control-plane machine. These are baseline prerequisites, not production sizing. Production resource requirements depend on the number of workloads, Pods and expected traffic.

# 13. Have you worked with Ansible? What is Ansible used for in configuration management?

### Answer

Yes. I have worked with Ansible for configuration management and automation.

Ansible helps us manage multiple servers from one control machine. It usually connects over SSH, so we do not need to install an agent on every Linux server.

We can use it to:

- Install or update packages.
- Create users and groups.
- Manage files and permissions.
- Configure services.
- Apply common settings across multiple servers.

For example, instead of manually installing a package on 50 servers, I can use one Ansible playbook to perform the task on all selected servers.

# 14. What is an Ansible playbook, and what does it do?

### Answer

An Ansible playbook is a YAML file that contains a set of tasks.

It tells Ansible:

- Which servers to target.
- Which tasks to perform.
- Which modules to use.
- What the desired final configuration should be.

For example, a playbook can install Nginx, start the service and make sure it is enabled after a server reboot.

Ansible modules are commonly idempotent, which means running the same task again should not make unnecessary changes if the required state is already achieved.

# 15. How is an Ansible playbook executed?

### Answer

First, I define the target servers in an inventory file. Then I write the required tasks in a playbook and run it using the ansible-playbook command.

For example:

~~~bash
# Run the playbook using the inventory file
ansible-playbook -i inventory.ini install-nginx.yml  # Run an Ansible playbook.

# Check what changes would happen without applying them
ansible-playbook -i inventory.ini install-nginx.yml --check  # Run an Ansible playbook.
~~~

The first command executes the playbook. The second command runs it in check mode to show the changes it would make, where the tasks support check mode.

# 16. What is AWS Lambda, why is it used, and what purpose does it serve?

### Answer

AWS Lambda is a serverless compute service. It allows us to run code without managing EC2 servers.

We upload our code as a Lambda function and configure an event or trigger. When that event happens, Lambda runs the code.

Examples:

- Run a function when a file is uploaded to S3.
- Process messages from SQS.
- Run backend code through API Gateway.
- Perform scheduled automation.
- Process events from EventBridge.

The main benefit is that AWS manages the underlying servers and scaling for the function. We focus on the code and the event it needs to process.

# 17. [Unclear transcript wording] What was meant by the term PPC?

### Answer

The term PPC is unclear in the transcript, and I would not assume its full form.

I would politely ask the interviewer:

"Could you please clarify what PPC stands for in this context?"

Once the interviewer confirms the full form, I can explain the relevant service or concept. It is better to clarify an unclear acronym than give an unrelated answer.

# 18. What is the difference between a Security Group and a Network ACL (NACL)?

### Answer

Both are used to control network traffic in AWS.

A **Security Group** is attached to an EC2 network interface and controls traffic going to and from the resource.

A **Network ACL** is attached at the subnet level and controls traffic entering and leaving that subnet.

For example, I can use a Security Group to allow HTTPS traffic to a web server. A NACL can provide an additional traffic-control layer for the whole subnet.

# 19. How do Security Groups and NACLs differ in statefulness and in the level at which they operate?

### Answer

| Security Group | Network ACL |
|---|---|
| Works at the resource or network-interface level. | Works at the subnet level. |
| Stateful. | Stateless. |
| Supports allow rules. | Supports allow and deny rules. |
| Return traffic is automatically allowed for an established permitted connection. | Return traffic must be allowed separately in the rules. |
| Rules are evaluated together. | Rules are evaluated in number order, starting with the lowest number. |

In simple words, Security Groups protect individual resources, while NACLs provide an additional subnet-level control.

# 20. What is the difference between Terraform and AWS CloudFormation, and when would you use each?

### Answer

Both are Infrastructure as Code tools. They help us create and manage infrastructure using configuration files.

**Terraform:**

- Uses HashiCorp Configuration Language (HCL).
- Supports AWS and other cloud providers.
- Uses a state file to track managed resources.
- Supports reusable modules.
- I would choose it when I need multi-cloud support or reusable infrastructure across different environments.

**AWS CloudFormation:**

- Is an AWS-native Infrastructure as Code service.
- Uses YAML or JSON templates.
- Creates and manages AWS resources through stacks.
- Integrates directly with AWS services.
- I would choose it when the infrastructure is AWS-focused and the team prefers the native AWS service.

In short, Terraform is a strong choice for multi-cloud and reusable infrastructure, while CloudFormation is a native choice for AWS infrastructure.

# 21. What is an Internet Gateway in a VPC? Explain the architecture of a VPC and its traffic flow.

### Answer

An Internet Gateway is a VPC component that allows communication between a VPC and the internet.

A basic VPC contains:

- **VPC:** Our logically isolated network in AWS.
- **Subnets:** Divide the VPC IP range into smaller networks across Availability Zones.
- **Route Tables:** Decide where network traffic should go.
- **Internet Gateway:** Provides an internet route for public subnets.
- **NAT Gateway:** Allows private subnet resources to initiate outbound internet connections.
- **Security Groups and NACLs:** Control network traffic.

Simple architecture:

~~~text
             Internet
                 |
                 v
        Internet Gateway
                 |
                 v
             VPC
                 |
          Public Subnet
                 |
           Load Balancer
                 |
                 v
          Private Subnet
                 |
          Application EC2
                 |
                 v
          Database Subnet
                 |
              Database
~~~

**Traffic flow:**

1. A customer sends a request to the public endpoint.
2. The request reaches the load balancer in the public subnet.
3. The load balancer forwards it to the application in the private subnet.
4. The application communicates with the database in the database subnet.
5. The response comes back through the application and load balancer to the customer.

For a public subnet, its route table has a route to the Internet Gateway, and an internet-facing instance also needs a public IP address. Private instances normally use a NAT Gateway for outbound internet access. The database should not be directly exposed to the internet.

# 22. How do you check CPU metrics in Linux? Which commands do you use?

### Answer

I use a few simple Linux commands:

~~~bash
# Show CPU and process usage in real time
top  # View running processes and resource usage.

# Show CPU usage for each processor
mpstat -P ALL 1  # Check CPU usage.

# Show CPU, memory and process information every second
vmstat 1  # Check CPU and memory activity.

# Show the processes using the most CPU
ps -eo pid,comm,%cpu --sort=-%cpu  # List processes using the most CPU.
~~~

I generally start with top to check overall CPU usage and identify which processes are consuming the most CPU.

If needed, I also check load average using uptime and historical CPU usage using sar, if sysstat is installed and collecting data.

# 23. What is the difference between AWS CloudTrail and Amazon CloudWatch?

### Answer

Both services are used for monitoring and troubleshooting, but they have different purposes.

**CloudTrail:**

CloudTrail records AWS account activity and API calls. It helps answer questions such as: who stopped an EC2 instance, who changed a Security Group, or who modified an IAM policy?

**CloudWatch:**

CloudWatch monitors the performance and health of AWS resources and applications. It collects metrics and logs and allows us to configure alarms.

For example:

- If EC2 CPU usage is high, I check CloudWatch.
- If I want to know who changed an EC2 Security Group, I check CloudTrail.

In simple words, CloudTrail tells us what action happened and who performed it. CloudWatch tells us how the system is performing.

# 24. What is an event rule in the AWS context?

### Answer

In AWS, an event rule generally refers to an Amazon EventBridge rule, which was previously associated with CloudWatch Events.

An event rule listens for events and checks whether they match a defined condition. When there is a match, it sends the event to a target.

For example:

- When an EC2 instance changes state, an event rule can trigger a Lambda function.
- When a specific AWS API event happens, it can send a notification.
- A rule can also match events from an application or another AWS service.

A rule can send events to targets such as Lambda, SNS, SQS or other supported services. For new scheduled tasks, AWS also provides EventBridge Scheduler.

# 25. What is S3 versioning?

### Answer

S3 Versioning keeps multiple versions of the same object in an S3 bucket.

For example, if I upload a file named report.txt and later upload another file with the same name, S3 can keep the older version and create a new version.

Benefits:

- Recover a file after an accidental overwrite.
- Recover an object after a normal delete operation by removing the delete marker or restoring an earlier version.
- Keep a history of object changes.

One important point is that storing multiple versions can increase storage cost. We can use lifecycle rules to manage older versions.

# 26. What is the difference between an EBS snapshot and an AMI, and when would you use each?

### Answer

An **EBS snapshot** is a point-in-time backup of an EBS volume. I use it when I need to back up a disk or restore volume data.

An **AMI**, or Amazon Machine Image, is an image that we use to launch new EC2 instances. It contains the information required to launch the instance, including snapshots of its EBS-backed volumes where applicable.

For example:

- If I need a backup of an EC2 data volume, I create an EBS snapshot.
- If I need to launch multiple EC2 instances with the same operating system and application setup, I create or use an AMI.

In simple words, a snapshot is mainly for volume backup, while an AMI is for launching EC2 instances.

# 27. What is a Persistent Volume (PV), and what is a Persistent Volume Claim (PVC) in Kubernetes? What is the difference between them?

### Answer

A **Persistent Volume (PV)** is a storage resource available in the Kubernetes cluster.

A **Persistent Volume Claim (PVC)** is a request made by an application for storage.

For example, a database Pod needs 10 GB of storage. The application team creates a PVC requesting 10 GB. Kubernetes binds it to a suitable PV or dynamically creates storage through a StorageClass.

The simple difference is:

- PV is the actual storage resource.
- PVC is the request for that storage.

This allows Pods to use persistent storage without needing to know all the details of how the storage is provided.

# 28. What are HPA and VPA in Kubernetes, and how do they work?

### Answer

HPA and VPA are used for Kubernetes resource scaling.

**HPA – Horizontal Pod Autoscaler**

HPA increases or decreases the number of Pods based on metrics such as CPU, memory or custom application metrics.

For example, if CPU usage increases above the configured target, HPA can increase the number of application Pods.

**VPA – Vertical Pod Autoscaler**

VPA adjusts or recommends CPU and memory requests for existing application containers based on their usage.

For example, if a Pod regularly needs more memory than its configured request, VPA can recommend a higher memory request.

In simple words, HPA adds or removes Pods. VPA adjusts the CPU and memory allocated to Pods.

# 29. In a production environment, which would you use - HPA or VPA - and what triggers their scaling or recommendations?

### Answer

It depends on the application.

For a stateless web application or API that receives changing traffic, I would generally use **HPA** because it can add more Pods when demand increases.

For resource right-sizing, I would use **VPA** to understand whether the CPU and memory requests are too high or too low.

**What triggers them?**

- **HPA:** Current metrics such as CPU utilization, memory utilization or configured custom metrics. It compares the observed value with the target and changes the replica count.
- **VPA:** Current and historical CPU and memory usage. Its recommender calculates suitable resource requests. Depending on its update mode, it can recommend changes or apply them to Pods, sometimes by recreating or evicting Pods.

In production, I would commonly use HPA for application scaling and VPA in recommendation mode for resource right-sizing. I would test the combination carefully because HPA and VPA can conflict when both try to control the same CPU or memory metric.

# 30. [Unclear transcript wording] What resources are available in EWS?

### Answer

The term EWS is unclear in the transcript. I would first ask:

"Could you please confirm whether you mean AWS resources or an internal platform called EWS?"

If the interviewer means **AWS**, I would answer:

AWS provides services across different areas:

- **Compute:** EC2, Lambda, ECS and EKS.
- **Storage:** S3, EBS and EFS.
- **Networking:** VPC, Subnets, Internet Gateway, NAT Gateway, Route 53 and Load Balancers.
- **Database:** RDS, DynamoDB and ElastiCache.
- **Security:** IAM, KMS, Security Groups, WAF and Secrets Manager.
- **Monitoring:** CloudWatch and CloudTrail.

I would explain the services relevant to the role rather than listing every AWS service.

---

## Accuracy Notes

- The introduction and experience details are based on the supplied resume and interview-preparation profile: 5+ years, TCS, AWS Dev Operations / Cloud Infrastructure Operations, Linux, AWS, Terraform, Kubernetes deployment support, monitoring, Bash/Python, RHCSA, Azure Fundamentals and AWS Solutions Architect – Associate exam cleared on 21 November 2026.
- Do not claim hands-on experience with every AWS service or every Kubernetes control-plane component simply because the concept is explained here. Distinguish operational exposure from independent implementation.
- Question 17 contains an unclear transcript term, PPC. Its intended meaning is not confirmed, so the answer asks for clarification rather than guessing.
- Question 30 contains an unclear transcript term, EWS. The answer asks whether the interviewer meant AWS or an internal platform, then gives an AWS answer conditionally.
- Terraform's standalone refresh command is deprecated. The guide uses refresh-only plan/apply as the safer current approach.
- EBS volume families and variants can change over time. The answer distinguishes the five storage families from their volume codes.

## Official Technical References

- AWS Elastic Load Balancing overview: https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html
- AWS Application Load Balancer: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html
- AWS Network Load Balancer: https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html
- AWS Gateway Load Balancer: https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html
- Amazon EBS volume types: https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html
- Terraform modules: https://developer.hashicorp.com/terraform/language/modules
- Terraform locals: https://developer.hashicorp.com/terraform/language/values/locals
- Terraform import: https://developer.hashicorp.com/terraform/cli/commands/import
- Terraform refresh-only: https://developer.hashicorp.com/terraform/cli/commands/refresh
- Kubernetes architecture: https://kubernetes.io/docs/concepts/architecture/
- Kubernetes kubeadm prerequisites: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
- Ansible playbooks: https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html
- AWS CloudTrail or CloudWatch: https://docs.aws.amazon.com/decision-guides/latest/decision-guides/cloudtrail-or-cloudwatch.html
- AWS EventBridge rules: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html
- AWS VPC Internet Gateway: https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html
- AWS S3 Versioning: https://docs.aws.amazon.com/AmazonS3/latest/userguide/versioning-workflows.html
- AWS EBS snapshots: https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html
- AWS EC2 AMI creation: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html
- Kubernetes Persistent Volumes: https://kubernetes.io/docs/concepts/storage/persistent-volumes/
- Kubernetes HPA: https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/
- Kubernetes VPA: https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
