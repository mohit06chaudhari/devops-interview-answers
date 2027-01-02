# Interview Questions : Unidentified Company – GCP DevOps Interview

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

## Questions

1. How many years of experience do you have in GCP?
2. Have you worked on a GCP landing zone or GCP foundation? What does it mean?
3. What is the GCP resource hierarchy, and how and when do you use it?
4. How would you design the folder and project hierarchy for multiple projects?
5. How do you provide project-level access?
6. Where do you create user accounts in GCP?
7. Can you create users and groups in the GCP IAM console?
8. What do you mean by Shared VPC?
9. Can you create one VPC with subnets in multiple regions?
10. How do you ensure the security of a Compute Engine VM?
11. How do you ensure that a Compute Engine VM is not publicly accessible?
12. How do you ensure that a VM does not have direct internet access?

---

## Interview Questions Category wise

### 1. GCP Experience and Foundation
- How many years of experience do you have in GCP?
- Have you worked on a GCP landing zone or GCP foundation? What does it mean?

### 2. Resource Hierarchy and IAM
- What is the GCP resource hierarchy, and how and when do you use it?
- How would you design the folder and project hierarchy for multiple projects?
- How do you provide project-level access?
- Where do you create user accounts in GCP?
- Can you create users and groups in the GCP IAM console?

### 3. GCP Networking and VM Security
- What do you mean by Shared VPC?
- Can you create one VPC with subnets in multiple regions?
- How do you ensure the security of a Compute Engine VM?
- How do you ensure that a Compute Engine VM is not publicly accessible?
- How do you ensure that a VM does not have direct internet access?

---

# Answers

## 1. How many years of experience do you have in GCP?

**Suggested answer:**

"I have 5+ years of overall DevOps and cloud infrastructure experience, mainly in AWS. GCP is listed in my V8 technical skills, but the resume does not state how many years I have worked specifically on GCP or describe the GCP tasks I performed.

I would give a GCP-only duration only after checking my project records. I would not count my full five-plus years of overall experience as GCP experience."

**Before the interview:** Confirm the GCP project start and end dates from your work records. Do not substitute total DevOps experience for GCP-specific tenure.

## 2. Have you worked on a GCP landing zone or GCP foundation? What does it mean?

**Suggested answer:**

"My V8 resume lists GCP as a cloud platform skill, but it does not document that I designed or owned an enterprise GCP landing zone. I understand what a landing zone means.

A GCP landing zone is the secure and governed foundation created before teams deploy workloads. It establishes the organization and folder hierarchy, project provisioning, identity and access management, network connectivity, security guardrails, logging, monitoring, billing and policy controls.

It gives application teams a standard way to create and operate projects without rebuilding security and networking from scratch each time."

**Typical landing-zone building blocks:**
- Organization, folders and project structure.
- Central identity through Cloud Identity or Google Workspace.
- Group-based IAM and least-privilege roles.
- Organization policies and audit logging.
- Shared VPC or an approved network architecture.
- Centralized logging, monitoring and security services.
- Billing accounts, budgets and cost visibility.
- Project provisioning through Terraform or approved automation.

## 3. What is the GCP resource hierarchy, and how and when do you use it?

**Suggested answer:**

"Google Cloud has a hierarchy of Organization, Folders and Projects. The Organization is the top-level root for the company. Folders group projects by business unit, team or environment. Projects contain cloud resources such as Compute Engine VMs, GKE clusters and Cloud Storage buckets.

I understand how this hierarchy can be used to manage access and policies centrally. For example, security rules can be applied at the organization or folder level and inherited by child resources. Project-level roles can then give an application team access only to the project they manage."

**Hierarchy:**

`Organization → Folders → Projects → Resources`

Folders are optional. Projects are the main boundary for APIs, billing association, resource organization and IAM policy attachment.

## 4. How would you design the folder and project hierarchy for multiple projects?

**Suggested answer:**

"I would design it around the company's business structure, security boundaries and environment separation. For example, under the organization I might create folders for Production, Non-Production, Shared Infrastructure and Sandbox, or folders for business units with environment folders below them.

I would create separate projects for applications or workloads that need independent IAM, billing, quotas and lifecycle. Shared networking and central logging could live in dedicated platform projects. I would apply organization policies and baseline controls at the highest practical level, then grant team access through groups at folder or project level."

**Illustrative design:**

~~~text
Organization
├── Production
│   ├── payments-prod
│   └── customer-prod
├── Non-Production
│   ├── payments-dev
│   ├── payments-test
│   └── customer-stage
├── Shared Infrastructure
│   ├── network-host
│   ├── logging-security
│   └── platform-tools
└── Sandbox
    └── team-sandbox-projects
~~~

The exact structure depends on the organization's trust boundaries, regulatory needs and ownership model. Avoid creating one project for every small resource; project boundaries should be intentional.

## 5. How do you provide project-level access?

**Suggested answer:**

"I would grant access through IAM by assigning the required role to a user or, preferably, a Google Group at the project level. I would follow least privilege and use predefined roles where possible instead of basic Owner or Editor roles.

For example, developers who only need to deploy application resources should receive the specific deployment permissions required, not project-wide Owner access. I would also review inherited permissions from folders and the organization because a project policy may not show the full effective access by itself."

**Typical process:**
1. Identify the person or group and the task they need to perform.
2. Select the narrowest suitable predefined role.
3. Grant it at the appropriate resource level.
4. Verify inherited organization and folder permissions.
5. Test access and review audit logs.
6. Revalidate access periodically and remove it when no longer required.

## 6. Where do you create user accounts in GCP?

**Suggested answer:**

"Human user accounts are normally created and managed in the organization's identity provider, such as Google Workspace or Cloud Identity, not directly inside the Google Cloud IAM console.

IAM then grants those identities access to cloud resources through roles and policies. For automation and applications, I use service accounts or supported workload identity mechanisms rather than creating a human user account."

**Distinction:**
- Human users and groups: Cloud Identity or Google Workspace.
- Access to resources: IAM allow policies at organization, folder, project or resource level.
- Workload identity: service accounts or Workload Identity Federation, depending on the workload.

## 7. Can you create users and groups in the GCP IAM console?

**Suggested answer:**

"No, not normally. The IAM console is used to grant permissions to existing principals such as users, Google Groups, service accounts and federated identities. User and group lifecycle is managed through Cloud Identity or Google Workspace by the identity administrator.

In the IAM console, I can add an existing user or group to a project's allow policy and assign the required role. For automation, I can create and manage service accounts if I have the appropriate permissions."

**Interview point:** Do not confuse adding a user as an IAM principal with creating the user's identity account.

## 8. What do you mean by Shared VPC?

**Suggested answer:**

"Shared VPC allows multiple projects in the same organization to use a common VPC network. One project is designated as the host project, where the VPC network, subnets, routes and firewall rules are managed. Other projects are attached as service projects, and their workloads can use approved subnets from the host project.

This allows the networking team to maintain central control while application teams deploy VMs or GKE workloads in their own projects. Access is delegated through IAM roles such as Shared VPC Admin and Network User."

**Simple picture:**

`Host project (shared VPC and subnets) ← Service projects (application workloads)`

**Benefits:** Central network governance, consistent firewall controls, reuse of IP address ranges and separation of network administration from application administration.

## 9. Can you create one VPC with subnets in multiple regions?

**Suggested answer:**

"Yes. A Google Cloud VPC network is a global resource, and its subnets are regional resources. The design can use one VPC network with subnets in different regions, such as one subnet in asia-south1 and another in europe-west1.

Resources in those regions can use the same VPC network, subject to routing, firewall rules and IP planning. This is different from AWS, where a VPC is regional."

**Important distinction:**
- GCP VPC network: global.
- GCP subnet: regional.
- Compute Engine VM: placed in a zone and attached to a subnet in its region.

## 10. How do you ensure the security of a Compute Engine VM?

**Suggested answer:**

"I use defence in depth. I avoid unnecessary external IP addresses, restrict inbound firewall rules, use OS Login or centralized identity where appropriate, and apply least-privilege IAM to the VM's service account.

I also use Shielded VM where supported, keep the operating system patched, use secure images, encrypt disks, restrict metadata access, enable audit and system logging, and monitor the VM. Administrative access should be through an approved path such as IAP TCP forwarding or a controlled bastion rather than exposing SSH broadly to the internet."

**Security checklist:**
- No external IP unless explicitly required.
- Firewall rules allow only approved source ranges and ports.
- OS Login and IAM-based access for administrators.
- Dedicated service account with minimum permissions.
- Disable unnecessary service-account scopes and APIs.
- Shielded VM features where compatible.
- Patch OS and packages; use hardened images.
- Enable disk encryption, audit logging and monitoring.
- Protect secrets; do not store service-account keys on the VM.
- Use IAP or approved private access for administration.

## 11. How do you ensure that a Compute Engine VM is not publicly accessible?

**Suggested answer:**

"I would create the VM without an external IP address, restrict VPC firewall ingress to approved internal sources, and avoid public load balancer or forwarding-rule exposure unless the workload requires it.

For administrator access, I would use IAP TCP forwarding or a controlled private access path. I would also check that no other interface, forwarding rule or proxy is exposing the VM publicly. Removing an external IP alone is not enough if firewall or load-balancer rules expose another path."

**Checks:**
- NIC has no external IP address.
- VPC firewall rules do not allow broad ingress such as `0.0.0.0/0` to SSH or RDP.
- No public forwarding rule points to the VM.
- Access is through IAP, VPN, Interconnect or an approved bastion.
- Service account permissions are limited.

## 12. How do you ensure that a VM does not have direct internet access?

**Suggested answer:**

"I would create the VM without an external IP address and ensure the network design does not provide a default route through an internet gateway path for that VM. If the VM only needs to call Google APIs, I can enable Private Google Access on the subnet. That allows access to supported Google APIs without assigning a public IP.

If the VM needs outbound access to the general internet but should not have a public IP, I would use Cloud NAT with controlled egress. But if the requirement is no direct internet access at all, I would not configure public Cloud NAT; I would restrict egress using firewall rules and route design."

**Distinguish the requirements:**
- No public inbound access: no external IP and restrictive ingress firewall.
- Access to Google APIs only: Private Google Access, with appropriate DNS and firewall settings.
- Outbound internet without VM external IP: Cloud NAT.
- No internet egress: no public NAT/proxy route and explicit egress restrictions.

---

# Resume Alignment and Accuracy Notes

The candidate profile is aligned exclusively to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**: **DevOps Engineer** with 5+ years of experience; TCS (April 2021–Present) as an AWS Dev Operations Engineer in Cloud Infrastructure Operations; Pune, India; serving notice period with one month remaining; B.E. Mechanical Engineering, University of Mumbai, 2019; AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals. The resume supports AWS infrastructure operations, Terraform, CloudFormation, Ansible, Jenkins, GitLab CI/CD, Git/GitHub/GitHub Actions, Docker, Kubernetes (EKS, GKE, Minikube), Helm, monitoring, Python and Bash. V8 also documents ServiceNow platform development, AWS security patching and passwordless authentication using managed identities. Linux administration is a supporting skill, not the candidate’s primary job title. GCP is listed in the skills section, but the resume does not state GCP-only years or give detailed GCP project responsibilities. The resume does not name a client or a specific project. Do not claim tools, implementation details, project metrics or ownership that the resume does not support. Preserve each interviewer question exactly as provided.
# Technical References

1. Google Cloud – Resource hierarchy: https://docs.cloud.google.com/resource-manager/docs/resource-manager-overview
2. Google Cloud – Resource hierarchy and access control: https://docs.cloud.google.com/iam/docs/resource-hierarchy-access-control
3. Google Cloud – Shared VPC: https://docs.cloud.google.com/vpc/docs/shared-vpc
4. Google Cloud – VPC networks and subnets: https://docs.cloud.google.com/vpc/docs/vpc
5. Google Cloud – Subnets: https://docs.cloud.google.com/vpc/docs/subnets
6. Google Cloud – Private Google Access: https://docs.cloud.google.com/vpc/docs/configure-private-google-access
7. Google Cloud – Cloud NAT overview: https://docs.cloud.google.com/nat/docs/overview
8. Google Cloud – IAP TCP forwarding: https://docs.cloud.google.com/iap/docs/using-tcp-forwarding

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
