# CGI – Interview Experience

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

> **Preparation note:** All 34 Round 1 questions and both Round 2 client-preparation questions are preserved verbatim. The supplied note says the interviewer specifically recommended the two Round 2 topics and that exact separate round-wise questions were not recorded. Candidate-specific answers are aligned to **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**. The resume confirms AWS infrastructure operations, CI/CD workflows, Terraform, containers, monitoring, Python and Bash. V8 also documents ServiceNow platform development, AWS security patching and passwordless authentication using managed identities. It does not confirm a dedicated DevSecOps project, named security-scanner integrations, Microsoft Fabric, Power BI, a particular threat-modelling framework or specific Python libraries.

## Candidate profile to use

- **Role:** AWS Dev Operations Engineer – Cloud Infrastructure Operations at Tata Consultancy Services (TCS).
- **Experience:** 5+ years in AWS infrastructure operations, enterprise Linux operations and production application delivery.
- **AWS:** EC2, VPC, IAM, S3, EBS, ELB/ALB, Auto Scaling, EKS, ECS, Lambda, Route 53, CloudWatch, AMIs, NAT and security groups.
- **Infrastructure / delivery:** Terraform, CloudFormation, Ansible, Git, GitHub, GitHub Actions, Jenkins, GitLab CI/CD, AWS CodePipeline, Maven, Docker, Kubernetes (EKS, GKE, Minikube) and Helm.
- **Monitoring / security:** CloudWatch, Prometheus, Grafana, Nagios, Splunk, Kibana, IAM, least privilege, MFA, Secrets Manager, KMS, GuardDuty, WAF and Security Hub.
- **Automation / operating systems:** Python, Bash, cron, RHEL, SUSE, CentOS 7, Ubuntu, Solaris and HP-UX.
- **Certifications:** AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.
- **Important boundaries:** V8 does not name SAST/DAST/SCA scanners, an IaC scanner, a threat-modelling framework, Microsoft Fabric, Power BI, or Python libraries. It does not give a detailed production incident narrative or a specific DevSecOps project. Do not invent these details.

---

# ROUND 1 – TECHNICAL

### 1. Did you receive the Job Description (JD)?

**Answer:**

Yes, I have received and reviewed the job description. I understand that the role focuses on DevSecOps, cloud infrastructure, secure CI/CD and automation. I would like to understand the team's current toolchain and the balance between security engineering and platform engineering responsibilities.

### 2. How many years of experience do you have?

**Answer:**

I have 5+ years of IT experience, primarily in AWS cloud infrastructure operations, enterprise Linux and production application delivery. My current role at TCS is AWS Dev Operations Engineer in Cloud Infrastructure Operations.

### 3. How would you rate your Python coding/scripting skills out of 5?

**Answer:**

I would rate myself 3 out of 5. I can write and understand scripts for operational automation, work with files and command output, use conditions and loops, and handle basic errors. I am continuing to improve my coding depth, especially around reusable modules, APIs, testing and more complex data handling.

I would rather give an honest rating and demonstrate the level I can actually code than claim an advanced Python level.

### 4. Are you more inclined towards DevSecOps or software tooling engineering?

**Answer:**

I am more inclined towards DevSecOps and cloud platform engineering because my background is in AWS infrastructure, CI/CD workflows, containers, monitoring and operational security controls.

I am also interested in software tooling because automation and developer tooling make secure delivery easier. I see tooling as an important part of delivering DevSecOps consistently.

### 5. Tell me about your DevSecOps experience in brief.

**Answer:**

My background is in DevOps and cloud infrastructure operations, with security-related responsibilities and technologies listed in my resume. These include IAM least privilege, MFA, Secrets Manager, KMS, GuardDuty, WAF, Security Hub and S3 access controls.

I work with Terraform, CloudFormation, Jenkins, GitLab CI/CD, Docker and Kubernetes, so I understand where security controls fit into infrastructure provisioning and application delivery. I can explain how SAST, DAST, SCA and IaC scanning should be integrated, but my resume does not confirm that I personally configured named scanner products or owned a dedicated DevSecOps programme.

### 6. How do you design a secure CI/CD pipeline?

**Answer:**

For a banking application, such as an account or payment API, I would add security from source control through deployment:

1. Protect source branches and require pull-request reviews.
2. Scan for exposed secrets before code is merged.
3. Build in an isolated runner with restricted permissions.
4. Run unit tests, SAST and dependency checks.
5. Scan container images and infrastructure code.
6. Store versioned artifacts in a controlled repository.
7. Use short-lived deployment credentials and environment approvals.
8. Deploy through a controlled rollout and run health checks.
9. Keep pipeline logs and security findings for audit and investigation, without logging customer data, account numbers or payment credentials.

Critical findings should block release according to policy. Exceptions need approval, an owner and an expiry date. My resume confirms build/deployment workflows and cloud security technologies, but not every named scanning integration.

### 7. What security controls would you implement in Jenkins or GitHub Actions?

**Answer:**

For either tool, I would apply:

- Least-privilege access for users, jobs and runners.
- Protected branches and pull-request reviews.
- Secure credentials storage; never hard-code secrets.
- Short-lived cloud credentials using role assumption or OIDC where supported.
- Isolated or ephemeral build agents where appropriate.
- Pinned and trusted plugins or third-party actions.
- Restricted access to production deployment environments.
- Security scans and required quality gates.
- Audit logs and monitoring for pipeline changes.
- Regular patching of Jenkins, agents, plugins and workflow dependencies.

For Jenkins, I would also secure the controller, limit agent permissions and review plugin exposure. For GitHub Actions, I would restrict workflow token permissions and pin external actions to trusted immutable references where appropriate.

### 8. What is the difference between SAST, DAST, and SCA?

**Answer:**

- **SAST:** analyses source code or compiled code without running the application to find insecure coding patterns.
- **DAST:** tests a running application from the outside by sending requests and checking its behaviour.
- **SCA:** analyses third-party and open-source dependencies for known vulnerabilities and licence risks.

SAST is useful early during development, DAST is commonly run against a deployed test environment, and SCA can run when dependencies are resolved and during later vulnerability monitoring. They complement each other.

### 9. What is Shift Left Security?

**Answer:**

Shift Left Security means finding security issues earlier in the development lifecycle rather than waiting until final testing or production.

For example, code, dependencies, secrets and Terraform configuration can be checked during a pull request. Developers receive early feedback and can fix the issue before it becomes part of a release.

### 10. How do you secure Docker containers?

**Answer:**

I would use trusted and minimal base images, pin image versions, scan packages for vulnerabilities, and rebuild images regularly. I would run containers as non-root, drop unnecessary Linux capabilities, avoid privileged mode and use read-only filesystems where possible.

Secrets should not be copied into the image. I would also use a trusted registry, restrict image-pull permissions, apply resource limits and keep the runtime and host patched.

### 11. How do you secure Kubernetes?

**Answer:**

I would secure Kubernetes in layers:

- Use RBAC and least-privilege service accounts.
- Restrict access to the API server and use strong identity controls.
- Apply NetworkPolicy to limit Pod-to-Pod traffic.
- Run containers as non-root and avoid privileged workloads.
- Restrict Secret access and enable encryption at rest.
- Use trusted and scanned container images.
- Apply admission controls and Pod Security Standards.
- Patch cluster nodes, Kubernetes versions and add-ons.
- Collect audit logs and monitor suspicious activity.

For EKS, I would also review IAM integration, cluster endpoint exposure and the permissions of node and workload roles.

### 12. How do you secure an Azure environment?

**Answer:**

I would secure Azure through identity, network, data and monitoring controls:

- Use Microsoft Entra ID, RBAC and least privilege.
- Prefer Managed Identities for supported service-to-service access instead of storing credentials.
- Store secrets, keys and certificates in Azure Key Vault.
- Use private networking, Network Security Groups and restricted public exposure.
- Encrypt data at rest and in transit.
- Enable diagnostic logging and send relevant events to a central workspace.
- Use Defender for Cloud or the organisation's approved security-monitoring service.
- Apply Azure Policy for governance and configuration compliance.

My resume includes Azure Fundamentals, but its detailed hands-on cloud responsibilities are AWS-focused. I would explain Azure concepts and be clear about my practical depth.

### 13. What is AWS Key Vault?

**Answer:**

I would clarify the terminology respectfully: AWS does not have a service officially named **AWS Key Vault**. There is **Azure Key Vault**, which stores secrets, encryption keys and certificates. On AWS, the comparable services are mainly **AWS Secrets Manager** for application secrets and **AWS Key Management Service (KMS)** for encryption keys.

For example, an application can retrieve a database password from Secrets Manager using an IAM role, while KMS protects the secret at rest. Access is controlled through IAM and resource policies.

### 14. What is Managed Identity?

**Answer:**

Managed Identity is an Azure feature that gives an Azure resource an automatically managed identity in Microsoft Entra ID. The application can use that identity to obtain a token and access another supported service without storing a username, password or client secret in code.

There are two main types: system-assigned and user-assigned. System-assigned identity is tied to the lifecycle of one Azure resource. User-assigned identity is created as a separate resource and can be assigned to multiple supported resources.

My V8 resume documents support for passwordless authentication using managed identities. The resume does not specify the exact identity service or project scope, so I would explain only the implementation I personally handled. The Azure Managed Identity feature is similar in purpose to using an IAM role for an AWS workload, although the identity and token mechanisms are platform-specific.

### 15. What is Infrastructure as Code (IaC)?

**Answer:**

Infrastructure as Code means defining infrastructure using configuration files instead of creating every resource manually.

For example, Terraform can define a VPC, subnets, security groups and EC2 instances. The same configuration can be reviewed, version-controlled and used to create consistent environments.

### 16. Why do we use Infrastructure as Code?

**Answer:**

IaC makes infrastructure repeatable, consistent and easier to review. It reduces manual configuration errors and helps teams recreate environments.

It also supports code reviews, change history, automation, testing and controlled deployments. With reusable modules, teams can apply common standards across environments.

### 17. How do you secure Terraform deployments?

**Answer:**

I would secure Terraform deployments by:

1. Keeping state in a protected remote backend with encryption, access control and versioning.
2. Enabling state locking for concurrent team operations.
3. Never committing state files or credentials to Git.
4. Using short-lived cloud credentials or role assumption.
5. Restricting deployment permissions by environment.
6. Reviewing Terraform plans through pull requests before apply.
7. Scanning IaC for misconfigurations.
8. Pinning provider and module versions.
9. Keeping an audit trail of who changed and applied infrastructure.
10. Protecting production apply operations with approval gates.

The state file can contain sensitive values, so encryption alone is not enough; access must also be restricted.

### 18. How do you scan Terraform code?

**Answer:**

I would run IaC scanning in the pull-request pipeline before Terraform is applied. A tool such as Checkov or tfsec can examine Terraform files for insecure configurations.

The checks can identify public storage, open security groups, broad IAM permissions, missing encryption and other policy violations. I would review findings, fix genuine issues and block critical violations based on policy.

My resume confirms Terraform, but it does not name a dedicated IaC scanner as a tool I have used hands-on. I would explain the proposed scanning workflow rather than claim a specific implementation.

### 19. What is the difference between Terraform and Helm?

**Answer:**

Terraform is an infrastructure-as-code tool. It provisions and manages infrastructure such as VPCs, subnets, IAM roles, EC2 instances and managed Kubernetes clusters.

Helm is a package manager for Kubernetes. It packages Kubernetes resources into charts and helps install, configure, upgrade and roll back applications in a cluster.

In a common workflow, Terraform creates the cloud infrastructure and Kubernetes cluster, while Helm deploys applications into that cluster.

### 20. How do you monitor a production environment?

**Answer:**

I monitor infrastructure, application and service health using metrics, logs and alerts.

My resume lists CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana. For a banking service, I would monitor CPU, memory, disk, request latency, error rate, availability, database connections, queue lag and payment success/failure counts. I would use a correlation or transaction ID to trace a request across services, but never put sensitive customer or card data in logs.

I would also define meaningful thresholds, avoid noisy alerts, and ensure every critical alert has an owner and a runbook.

### 21. What are SLA, SLO, and SLI?

**Answer:**

- **SLI – Service Level Indicator:** the actual measurement of service performance, such as availability or request latency.
- **SLO – Service Level Objective:** the target for that measurement, such as 99.9% availability over a defined period.
- **SLA – Service Level Agreement:** a formal agreement with customers that defines service commitments and often consequences if they are not met.

In simple terms, the SLI is what we measure, the SLO is the target, and the SLA is the external commitment.

### 22. Describe a major production incident you handled using the STAR method.

**Answer:**

I would select a genuine incident from my TCS assignment and explain it using STAR. For a banking example, I would choose a real issue affecting an account or payment service, not invent an incident:

- **Situation:** what service was affected and what users or business process were impacted.
- **Task:** what I was responsible for during the incident.
- **Action:** which alerts, dashboards, logs and system checks I used; what I changed; and how I coordinated with other teams.
- **Result:** how service was restored and what preventive action followed.

My V8 resume documents a 40% reduction in MTTR through monitoring and observability improvements. I can use that result when explaining the monitoring improvement, but the resume does not provide a specific incident narrative. I should add a real incident's timeline and technical details from my own experience rather than invent them.

### 23. Have you used Python in DevSecOps?

**Answer:**

My resume lists Python for operational automation, but it does not state that I used Python to build a specific DevSecOps integration. I understand how Python can support DevSecOps tasks, such as calling scanner APIs, collecting vulnerability results, formatting reports, checking policy thresholds and creating tickets.

I would distinguish those possible use cases from scripts I have personally developed. I should name an actual DevSecOps script only if I have written and used it.

### 24. In what scenarios have you used Python?

**Answer:**

My resume lists Python and Bash for operational automation. I would describe the real operational tasks I have automated, including the input, processing, output and error handling.

Typical infrastructure use cases include collecting system or cloud information, checking service health, processing logs, calling APIs and generating reports. I would use a specific example from my own work in the interview and avoid claiming a script or measured saving that I cannot substantiate.

### 25. Have you worked with Microsoft Fabric or Power BI?

**Answer:**

Microsoft Fabric and Power BI are not listed in my current resume, so I would not claim hands-on experience with them.

I understand that Microsoft Fabric is an analytics platform covering data engineering, data integration, data warehousing and analytics, while Power BI is used to build reports and interactive dashboards. My monitoring experience is with tools such as Grafana, Prometheus and CloudWatch rather than Power BI.

### 26. What is the Secure Software Development Life Cycle (SSDLC)?

**Answer:**

SSDLC means including security activities throughout the software development lifecycle, from requirements and design through development, testing, release and maintenance.

The purpose is to identify security risks early, build secure applications, validate controls before release and continue monitoring for vulnerabilities after deployment.

### 27. What are the phases of the Secure SDLC?

**Answer:**

A typical Secure SDLC includes:

1. **Requirements:** identify security, privacy and compliance requirements.
2. **Design:** perform threat modelling and define secure architecture.
3. **Development:** follow secure coding standards and protect source code and secrets.
4. **Build and integration:** run SAST, SCA, secret scanning and IaC checks.
5. **Testing:** run DAST, security testing and penetration testing where required.
6. **Release:** review findings, approvals, artefact integrity and deployment access.
7. **Operations:** monitor logs, patch vulnerabilities, manage access and respond to incidents.
8. **Retirement:** remove access, securely dispose of data and decommission resources.

Security is continuous; it is not a single stage before production.

### 28. How would you improve Secure SDLC adoption across your engineering team?

**Answer:**

I would start by understanding the team's current development workflow and the main security gaps. Then I would introduce standard pipeline templates with fast, useful checks such as secret scanning, dependency analysis and code-quality gates.

I would work with developers to explain findings and provide secure coding guidance, rather than just sending scanner reports. I would define clear severity thresholds, ownership and remediation targets, and measure improvements such as vulnerabilities found before merge, time to remediate and false-positive rates.

I would begin with a pilot application, collect feedback and then expand the controls across teams.

### 29. What is Threat Modeling?

**Answer:**

Threat Modeling is a structured way to identify how an application or system could be attacked before or during implementation.

We look at assets, users, trust boundaries, data flows, entry points and dependencies. Then we identify threats, assess their impact and decide which controls reduce the risk.

For example, for a banking payment API, I would consider unauthorised transfers, credential theft, request tampering, duplicate payment requests, data exposure, denial of service and misuse of privileged operations.

### 30. Which threat modeling framework have you used?

**Answer:**

My current resume does not list a threat-modelling framework that I have used hands-on, so I would not claim one.

I understand the **STRIDE** framework: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service and Elevation of Privilege. I can use it to structure a threat discussion, but I would distinguish familiarity with the framework from formal project implementation.

### 31. What Python libraries have you used?

**Answer:**

My resume lists Python but does not specify individual libraries. I would name only libraries I have actually used in my scripts.

For common DevOps automation, Python's standard libraries such as os, subprocess, json, csv, pathlib and logging are useful. The requests library is commonly used for REST APIs, but I would claim hands-on use only if I have actually used it. I would also be ready to explain one real script that uses the library I mention.

### 32. Do you have any questions for me?

**Answer:**

Yes, thank you. I would like to understand how security is integrated into the engineering team's development workflow today. Which security controls are mandatory in the pipeline, and what would you expect this role to own or improve during the first three to six months?

### 33. How would you handle a false positive reported by a security scanner?

**Answer:**

I would first review the finding and understand why the scanner flagged the code or configuration. For a banking payment API, I would check the affected validation logic and data flow, confirm whether transaction or customer data is exposed, and verify whether the issue is actually exploitable.

If it is genuine, I would raise a remediation task and work with the owner to fix it. If it is a false positive, I would collect evidence, document the reason and request approval from the security owner before suppressing it.

I would keep suppressions narrow and traceable, with an owner and review date. I would not disable the entire rule or scanner just to make the pipeline pass.

### 34. Explain your experience using real-world, scenario-based DevSecOps examples.

**Answer:**

My documented experience is strongest in AWS infrastructure operations and production application delivery. In the banking-domain context, I can explain how security controls fit into account or payment service workflows:

- **Access security:** use IAM roles, least privilege and MFA rather than shared credentials.
- **Secret handling:** keep credentials out of source code and use Secrets Manager and KMS with controlled access.
- **Infrastructure changes:** use Terraform or CloudFormation with review and controlled deployment.
- **Application delivery:** use Git, Maven, Jenkins and GitLab workflows with validation and approvals.
- **Container security:** use trusted images, non-root execution, restricted permissions and vulnerability checks as part of a secure design.
- **Monitoring:** use CloudWatch, Prometheus, Grafana and log tools to detect service issues, transaction failures, latency spikes and downstream dependency problems.

My V8 resume documents monitoring and observability improvements that reduced MTTR by 40%. I would use a real incident or change example from my assignment to explain the exact situation, actions and result. I would not claim a named scanner integration or dedicated DevSecOps programme that is not supported by my resume.

---

# ROUND 2 – CLIENT INTERVIEW

> **Source note:** The interviewer specifically recommended preparing these questions for the client interview. Exact separate round-wise questions were not recorded. The questions below are retained as supplied and the answers are concise preparation responses.

### 1. How would you handle a false positive reported by a security scanner?

**Answer:**

I would inspect the finding and validate it against the actual code, configuration or dependency. If it is genuine, I would raise a remediation task. If it is a false positive, I would document the evidence and get approval from the security owner before suppressing it.

I would keep the suppression specific, with an owner and review date. I would never disable the complete scanner or suppress a critical finding without validation.

### 2. Explain your experience using real-world, scenario-based DevSecOps examples.

**Answer:**

My experience combines AWS infrastructure operations, CI/CD workflows, Terraform, containers, security-related AWS services and monitoring. For example, I can explain how I use least-privilege IAM, secure secret management, reviewed infrastructure changes, controlled application deployment and monitoring to support secure operations.

My resume also documents monitoring and observability improvements that reduced MTTR by 40%. I would use an actual incident or change from my assignment to explain the technical steps and my contribution. I would clearly separate those verified activities from security-scanner integrations that I understand conceptually but have not confirmed as hands-on work.

---

## Final interview reminders

1. Keep the introduction consistent with V8: DevOps Engineer with 5+ years of experience, TCS, AWS Dev Operations Engineer in Cloud Infrastructure Operations.
2. AWS is your strongest documented cloud platform. Azure Fundamentals is certified, but V8 does not show detailed Azure project ownership.
3. There is no AWS service officially named "AWS Key Vault." Clarify Azure Key Vault versus AWS Secrets Manager and AWS KMS.
4. Do not invent SAST, DAST, SCA or IaC scanner integrations, Python libraries, Microsoft Fabric, Power BI or a threat-modelling implementation.
5. Use the documented 40% MTTR improvement accurately. Do not change it into a deployment-time reduction or invent an incident story.
6. For false positives, validate, document, approve and narrowly suppress. Do not disable the scanner.
7. Round 2's two questions are preparation topics recommended by the interviewer, not confirmed separate questions asked in that round.

---

## References for product terminology

- [Microsoft Learn – Azure Key Vault concepts](https://learn.microsoft.com/en-us/azure/key-vault/general/basic-concepts) — explains Azure Key Vault and using Managed Identity to authenticate to it.
- [Microsoft Learn – Managed identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) — explains managed identities and obtaining Microsoft Entra tokens without application-managed credentials.
- [AWS documentation – Authentication and access control for AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access.html) — explains IAM-based access control and KMS encryption for secrets.

---

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
