# Accenture – Interview Experience 2

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

> **Preparation note:** The interviewer questions below are preserved verbatim from the supplied notes. Answers are aligned to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**. They distinguish confirmed resume details from concepts and proposed designs. Do not present a tool, project, team size, pipeline count, client, incident or implementation as personal hands-on experience unless it is independently true.

## Candidate profile to use

- **Role:** AWS Dev Operations Engineer – Cloud Infrastructure Operations at Tata Consultancy Services (TCS).
- **Experience:** 5+ years in AWS infrastructure operations, enterprise Linux operations and production application delivery.
- **Cloud:** AWS is the strongest and most detailed platform in the resume. Azure Fundamentals is certified. GCP is listed in skills, but the resume does not state GCP-only years or detailed GCP project responsibilities.
- **Tools listed:** AWS, Terraform, CloudFormation, Ansible, Git, GitHub, GitHub Actions, Jenkins, GitLab CI/CD, AWS CodePipeline, Maven, Docker, Kubernetes (EKS, GKE, Minikube), Helm, Prometheus, Grafana, CloudWatch, Nagios, Splunk, Kibana, Python, Bash, ServiceNow and JIRA.
- **Security technologies listed:** IAM, least privilege, MFA, Secrets Manager, KMS, GuardDuty, WAF, Security Hub and S3 access controls.
- **Certifications:** AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.
- **Location / availability:** Resume location is Pune, India. It states serving notice period with one month remaining. Confirm current status before the interview because it can change.
- **Important boundaries:** The resume does not name a current client or project, give team or pipeline counts, list a previous employer, or establish hands-on implementation of Fortify, SonarQube, Trivy, Sonatype, JFrog Artifactory, Microsoft Sentinel, Kong, Azure AKS or GitHub Advanced Security. Answers below do not claim these details.

---

# ROUND 1 – TECHNICAL

### 1. Tell me about yourself.

**Answer:**

I’m a DevOps Engineer with 5+ years of experience in AWS infrastructure operations, enterprise Linux and production application delivery. I work at Tata Consultancy Services as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My technical experience covers AWS services such as EC2, VPC, IAM, S3, EBS, EKS, ECS, Lambda and CloudWatch, along with Terraform, CloudFormation, Jenkins, GitLab CI/CD, Docker and Kubernetes. I also use Python and Bash for operational automation and monitoring tools such as Prometheus, Grafana and Nagios. I hold RHCSA and Azure Fundamentals certifications, and I cleared the AWS Solutions Architect Associate exam. My current project is in the banking domain, where secure and reliable delivery is important for customer/account services and transaction workflows. I focus on controlled changes, protection of sensitive data, clear audit trails and service availability.

### 2. What is your current role/project?

**Answer:**

My current role is AWS Dev Operations Engineer in Cloud Infrastructure Operations at TCS. I support AWS infrastructure operations and production application delivery. My technical responsibilities and experience include AWS compute, networking, storage, IAM and monitoring services, infrastructure as code, build and deployment workflows, containers and production support.

My resume does not name a specific client or project. I would explain the actual application, environment and my contribution only after confirming the details I personally handle. I would not assign a client name or project architecture that is not part of my experience.

### 3. What is DevSecOps and how is it different from traditional DevOps?

**Answer:**

DevSecOps means integrating security into the complete software delivery process instead of checking security only before production. DevOps focuses on collaboration, automation and reliable delivery. DevSecOps adds security checks at every stage.

For example, during a pull request we can scan code and dependencies, scan the container image before pushing it to a registry, check infrastructure code, and enforce approval gates before deployment. The aim is to find and fix security issues early without unnecessarily slowing delivery.

### 4. How do you integrate security into the CI/CD pipeline?

**Answer:**

I would add security checks at the stages where they are most useful:

1. **Source:** protect branches, require pull-request reviews and scan for exposed secrets.
2. **Build:** run static code analysis and software dependency checks.
3. **Container:** scan the image and use trusted base images.
4. **Infrastructure:** validate Terraform and check for risky configurations.
5. **Release:** use restricted deployment permissions, approved secrets and environment approvals.
6. **After deployment:** monitor logs, metrics, alerts and security findings.

Critical findings should block release. Lower-risk findings should have an owner and remediation deadline. This is the pipeline design I would propose; I would not claim a particular scanner integration unless I had configured it.

### 5. Explain shift-left security approach.

**Answer:**

Shift-left means checking security as early as possible in development. Instead of waiting for a penetration test or production release, we check code, dependencies, secrets and infrastructure during development and CI.

For example, a developer raises a pull request. The pipeline checks the code and dependencies before the change is merged. This gives the developer quick feedback and makes the issue easier and cheaper to fix.

### 6. How do you secure secrets and credentials in pipelines?

**Answer:**

I avoid storing passwords, access keys or tokens directly in source code or pipeline files. I use a secret manager such as AWS Secrets Manager, restrict access through IAM roles, and give each pipeline only the permissions it needs. Secrets should be masked in logs, rotated, and never printed during a build.

For AWS workloads, I prefer temporary role-based credentials over long-lived access keys. V8 also documents support for passwordless authentication using managed identities. My resume lists AWS Secrets Manager, IAM, KMS and least-privilege practices; I would explain the exact implementation only for an environment I have personally worked on.

### 7. What is immutable infrastructure?

**Answer:**

Immutable infrastructure means we do not make repeated manual changes to a running server. When a change is required, we build a new server image or deployment version, test it, and replace the old one.

For example, instead of manually changing packages on many EC2 instances, we can build and validate a new AMI and roll it out gradually. This makes environments more consistent and rollback easier.

### 8. What are the common security risks in CI/CD systems?

**Answer:**

Common risks include exposed credentials, overly permissive pipeline permissions, untrusted third-party actions or plugins, vulnerable dependencies, compromised build agents, unverified artifacts, insecure container images and unprotected branches.

I would reduce these risks with least-privilege access, secret management, protected branches, trusted dependencies, runner isolation, artifact checks, security scanning and audit logs. Pipeline changes should also go through review.

### 9. Which CI/CD tools have you worked with?

**Answer:**

My resume lists Git, GitHub, GitHub Actions, Jenkins, GitLab CI/CD, AWS CodePipeline and Maven. In my TCS role, it specifically describes build and deployment workflows using Git, Maven, Jenkins and GitLab for Java, Python and Node.js applications.

I would explain the exact pipeline stages and my personal contribution based on the workflow I handled, rather than giving an unsupported pipeline count.

### 10. What deployment strategy are you using?

**Answer:**

The deployment approaches listed in my resume include rolling, blue-green and canary deployments. The correct strategy depends on the application, infrastructure and release risk.

A rolling deployment replaces instances or pods gradually. Blue-green maintains two environments and switches traffic after validation. Canary sends a small percentage of traffic to the new version first. I would name the strategy used by a particular application only after confirming that environment.

### 11. What are the other deployment strategies?

**Answer:**

The common strategies are:

- **Rolling:** replace instances or pods in batches.
- **Blue-green:** keep old and new environments and switch traffic after validation.
- **Canary:** send a small amount of traffic to the new release, then increase it.
- **Recreate:** stop the old version and start the new version; this can cause downtime.
- **A/B deployment:** direct selected user groups to different versions to compare behaviour.

The choice depends on downtime tolerance, rollback needs, traffic management and application compatibility.

### 12. After deployment, how do you roll back failed deployments?

**Answer:**

First, I confirm the failure using health checks, application logs, metrics and alerts. If the release is affecting users, I stop further rollout and follow the rollback procedure.

For Kubernetes, I can check rollout status and return to the previous Deployment revision. For a blue-green release, I can route traffic back to the stable environment. After recovery, I verify application health, inform stakeholders and investigate the root cause. I avoid making an unreviewed change during an incident.

### 13. Explain artifact repositories and the tools used.

**Answer:**

An artifact repository stores versioned build outputs such as JAR files, packages and container images. It gives teams a controlled location to publish, retrieve and promote the same artifact across environments.

For example, a Java application can be built with Maven and its JAR can be stored in a Maven-compatible repository. Container images are stored in a registry such as Amazon ECR. JFrog Artifactory is another repository product, but it is not listed in my resume, so I would explain its purpose rather than claim hands-on administration of it.

### 14. What are the differences between:
- SAST
- DAST
- SCA
- IAST

**Answer:**

- **SAST – Static Application Security Testing:** checks source code or compiled code without running the application. It can find coding issues early.
- **DAST – Dynamic Application Security Testing:** tests a running application from the outside, often by sending requests to identify runtime vulnerabilities.
- **SCA – Software Composition Analysis:** checks third-party libraries and packages for known vulnerabilities and licensing risks.
- **IAST – Interactive Application Security Testing:** observes the running application from inside while tests are executed, combining runtime information with code-level context.

They complement one another; one scan does not replace all the others.

### 15. How do you handle dependency vulnerabilities or repeated vulnerabilities?

**Answer:**

I first identify the affected package, version, severity and whether the vulnerable component is actually used. I share the finding with the application owner, check the vendor-fixed version, and agree on a remediation plan.

The team updates the dependency, runs unit and integration tests, rebuilds the artifact and repeats the scan. If an immediate fix is not possible, the risk must have an owner, an approved exception and an expiry date. Repeated findings should be tracked so the same vulnerable version is not reintroduced.

### 16. What is Zero Trust Security?

**Answer:**

Zero Trust means we do not automatically trust a user, device or service just because it is inside the corporate network. Every access request should be authenticated, authorized and evaluated based on context.

In practice, we use strong identity verification, MFA, least-privilege permissions, network segmentation, device checks and continuous monitoring. For cloud access, IAM roles should grant only the permissions required for the task.

### 17. Which containerization platform are you using?

**Answer:**

My resume lists Docker and Kubernetes, including Amazon EKS, GKE and Minikube, along with Helm. Docker is used to package applications into container images, while Kubernetes manages containerized workloads.

I would describe the exact cluster, image build and deployment tasks I have personally handled, and keep conceptual or lab exposure separate from production ownership.

### 18. Difference between Docker containers and VMs?

**Answer:**

A virtual machine runs its own guest operating system on a hypervisor. A container shares the host operating-system kernel and packages the application with its dependencies.

VMs generally provide stronger operating-system isolation but use more resources. Containers are lighter and start faster, which makes them useful for microservices and consistent application packaging.

### 19. How do you optimize Docker images?

**Answer:**

I use a small trusted base image, a multi-stage build when suitable, and install only the required packages. I copy only the application files needed at runtime, use a non-root user, and avoid storing secrets in the image.

I also pin important dependency versions and scan the final image. The aim is to reduce image size, attack surface and build or deployment time.

### 20. Have you worked with cloud technologies?

**Answer:**

Yes. AWS is my strongest cloud platform and is the most detailed in my resume. The services listed include EC2, VPC, IAM, S3, EBS, ELB and ALB, Auto Scaling, EKS, ECS, Lambda, Route 53 and CloudWatch.

My resume also lists Azure and GCP skills. I hold Microsoft Azure Fundamentals, but I would not claim detailed Azure or GCP project ownership that is not documented in my resume.

### 21. Difference between Azure DevOps and GitHub Actions?

**Answer:**

Azure DevOps is a broader platform that includes Azure Boards, Repos, Pipelines, Test Plans and Artifacts. GitHub Actions is GitHub's workflow automation service, closely integrated with repositories, pull requests and events.

Both can build, test and deploy applications. The choice depends on the existing source-control platform, integrations, governance and team requirements. My resume lists GitHub Actions and GitLab CI/CD, but not Azure DevOps Pipelines as hands-on experience.

### 22. What is Azure Key Vault?

**Answer:**

Azure Key Vault is a managed service for storing and controlling access to secrets, encryption keys and certificates. Applications can retrieve secrets securely using an identity instead of keeping credentials in source code or configuration files.

Access should be restricted through Azure role-based access control or the supported access model, and activities should be monitored. My resume lists AWS Secrets Manager and KMS; Azure Key Vault is a concept I can explain, not a confirmed hands-on tool from the resume.

### 23. Can you explain GCP IAM roles?

**Answer:**

GCP IAM controls who can do what on which resource. A principal, such as a user or service account, receives a role that contains a set of permissions.

The main role types are basic roles, predefined roles and custom roles. In production, I would follow least privilege, prefer service accounts for workloads, avoid broad primitive roles, and review access regularly. GCP is listed in my skills, but my resume does not describe a detailed GCP implementation.

### 24. How do you manage Terraform remote state securely?

**Answer:**

For AWS, I would store Terraform state in a private S3 bucket and enable encryption, versioning and restricted IAM access. I would use a locking mechanism supported by the Terraform version and backend configuration to prevent concurrent changes.

The state file may contain sensitive values, so access should be tightly controlled and it should never be committed to Git. I would also enable audit logging and a recovery process using state versions.

### 25. What is centralized logging?

**Answer:**

Centralized logging means collecting logs from different servers, applications and services into one platform. It makes troubleshooting easier because we can search and correlate events from one location.

For example, application logs, operating-system logs and load-balancer logs can be sent to a central logging platform. My resume lists CloudWatch, Splunk and Kibana, along with Prometheus and Grafana for monitoring and observability.

### 26. If deployment fails in production, how would you troubleshoot it?

**Answer:**

I first assess the impact and confirm whether the issue started with the latest release. For a banking payment API, I check deployment status, application logs, health checks, resource usage, configuration, secrets, network connectivity, database connections and downstream banking dependencies.

If users are affected and rollback is safe, I restore the last known-good version. I also confirm transaction status and reconcile in-flight requests before retrying, so a rollback does not create duplicate payments. Once service is stable, I identify the root cause, document the timeline and actions, and work with Development and QA to prevent recurrence.

### 27. If your CI pipeline becomes very slow, how would you optimize it?

**Answer:**

I would inspect stage-wise duration first to find the bottleneck. For a banking Java service, I would check Maven dependency downloads, unit tests, security checks, image build and deployment stages. Then I would parallelise independent checks, cache dependencies and avoid rebuilding unchanged components.

I would not remove mandatory security or quality gates just to make the pipeline faster. I would compare pipeline duration before and after the change to confirm the improvement.

### 28. Which project management tool are you using? Jira or Azure DevOps?

**Answer:**

My resume lists JIRA and ServiceNow. JIRA is used for tracking work such as stories, tasks, defects and sprint progress. ServiceNow is used for operational workflows such as incidents and changes.

Azure DevOps is another project and delivery platform, but it is not listed as a tool I have used in the resume.

### 29. Is there any portal where tasks are assigned/tracked?

**Answer:**

JIRA can be used to assign tasks, track status, record priorities and follow sprint work. For operational incidents and changes, ServiceNow provides ticket ownership, workflow, approvals and updates.

The actual portal depends on the team's process. I would name the portal used by my current team only after confirming the project-specific details.

### 30. Which organization are you currently working with?

**Answer:**

I am currently working with Tata Consultancy Services, also known as TCS, as an AWS Dev Operations Engineer in Cloud Infrastructure Operations.

### 31. You worked with PREVIOUS COMPANY NAME also, right?

**Answer:**

My current resume lists TCS from April 2021 to the present and does not list another employer. I would politely clarify that: "My current resume shows my employment with TCS from April 2021. Could you please confirm which previous company you are referring to?"

I would never invent a previous employer to fit the question.

### 32. Are you currently in Bangalore or Mumbai?

**Answer:**

My current resume lists Pune, India as my location. I would answer with my actual current location at the time of the interview and clarify my relocation preference honestly.

### 33. Do you have any questions for me?

**Answer:**

Yes, thank you. I would like to understand the team's current DevSecOps setup. Which cloud platform and CI/CD tools are used most in this role, and what would you expect the selected engineer to improve during the first three months?

---

# ROUND 2 – HR / MANAGERIAL

### 1. Can you introduce yourself?

**Answer:**

I’m a DevOps Engineer with 5+ years of experience in AWS infrastructure operations, enterprise Linux and production application delivery. I work at TCS as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My experience includes AWS, Terraform, CloudFormation, Jenkins, GitLab CI/CD, Docker, Kubernetes, monitoring and Python/Bash automation. I have RHCSA and Azure Fundamentals certifications, and I cleared the AWS Solutions Architect Associate exam.

### 2. What are your strengths and weaknesses?

**Answer:**

My strengths are troubleshooting, ownership and learning new technologies. I try to understand the actual cause of an issue instead of applying a temporary fix.

One area I am improving is going deeper into automation and cloud-native security. I work on that through hands-on practice and by applying what I learn to realistic scenarios.

### 3. What do you know about Accenture and this job role?

**Answer:**

Accenture is a global professional services company that works across technology, consulting, operations and digital transformation. From this interview process, I understand that the role needs a combination of DevOps, cloud infrastructure, CI/CD automation and security practices.

The role interests me because it brings together infrastructure reliability and secure application delivery. I would also like to understand the exact client environment and the balance between platform engineering, pipeline engineering and security responsibilities.

### 4. What are your short-term and long-term career goals?

**Answer:**

In the short term, I want to strengthen my contribution in cloud infrastructure, CI/CD automation and DevSecOps. I want to take responsibility for improving delivery reliability, security and operational efficiency.

Long term, I want to grow into a senior DevOps or platform engineering role where I can design reliable cloud platforms, improve engineering standards and mentor other engineers.

### 5. What is your total experience in IT, DevOps, and DevSecOps?

**Answer:**

I have 5+ years of IT experience, as stated in my current resume, with work focused on AWS cloud infrastructure operations, enterprise Linux and production application delivery. My experience includes DevOps practices such as infrastructure as code, CI/CD workflows, containers, monitoring and automation.

I understand DevSecOps controls and how they fit into a delivery pipeline. I would distinguish that knowledge from direct ownership of specific security scanners or a dedicated DevSecOps project.

### 6. Can you explain your recent project? What was your role and what was the objective of the project?

**Answer:**

My current role at TCS is AWS Dev Operations Engineer in Cloud Infrastructure Operations. The work described in my resume covers AWS infrastructure operations and production application delivery, including cloud services, infrastructure as code, build and deployment workflows, containers, monitoring and operational support.

The resume does not name a specific project or client. In the interview, I would use a real example from my current assignment and explain the objective, architecture, my exact tasks and outcome without inventing project details.

### 7. How many team members are working on your current project?

**Answer:**

I would give the actual team size from my current assignment. My resume does not mention a team count, so I should confirm it rather than guess. I can then explain the roles of the team members and how DevOps work is divided.

### 8. Are you the only DevOps/DevSecOps engineer in the project?

**Answer:**

I would clarify the actual team structure. My resume does not say whether I am the only DevOps engineer. A good answer should explain how responsibilities are shared across DevOps, Development, QA, Security and Operations.

### 9. Is there any difference between your responsibilities and those of the other team members? If yes, what are they?

**Answer:**

I would explain the actual division of work in my team. Generally, responsibilities may be split across infrastructure provisioning, CI/CD, application deployment, monitoring, incident management and security reviews.

I would clearly state which activities I own, which I support and which are handled by other teams. I would not claim architecture or security ownership without evidence.

### 10. How many projects have you completed so far?

**Answer:**

I would answer using the actual projects I have worked on and explain my contribution to each. My resume does not provide a project count, so I should not make up a number. I can describe the kinds of work I have supported: AWS infrastructure operations, application delivery, automation, monitoring and production support.

### 11. Have you worked on CI/CD pipelines?

**Answer:**

Yes. My resume lists Git, Maven, Jenkins and GitLab CI/CD, and specifically describes build and deployment workflows for Java, Python and Node.js applications. I also list GitHub Actions and AWS CodePipeline.

I can explain the pipeline flow from source checkout and build through testing, artifact handling and deployment, while being precise about which stages I personally configured or supported.

### 12. Have you worked on Google Cloud Platform (GCP)?

**Answer:**

GCP is listed among the cloud platforms in my resume, and Kubernetes skills include GKE. However, my resume does not state GCP-only years or provide detailed GCP project responsibilities. I would explain the GCP services and tasks I have genuinely worked with, and distinguish that from conceptual knowledge. My strongest documented cloud experience is AWS.

### 13. What is Kubernetes? What is Docker Swarm?

**Answer:**

Kubernetes is a container orchestration platform that manages deployment, scaling, service discovery, health checks and recovery of containerized applications across a cluster.

Docker Swarm is Docker's native container orchestration mode. It supports services, replicas and cluster management, but Kubernetes has a broader ecosystem and more advanced scheduling and extensibility.

My resume lists Docker and Kubernetes, including EKS, GKE and Minikube.

### 14. What unique skill or key strength do you have that makes you suitable for this role?

**Answer:**

I bring a combination of AWS infrastructure operations and application delivery experience. I can work across Linux, cloud services, infrastructure as code, CI/CD, containers and monitoring rather than looking at a pipeline in isolation.

That helps me connect deployment issues with infrastructure, networking, permissions and application health. I also focus on troubleshooting and operational ownership.

### 15. What is the impact of Artificial Intelligence (AI) in today's society and the IT industry?

**Answer:**

AI is improving productivity in areas such as software development, customer support, automation, data analysis and threat detection. In IT operations, it can help summarize alerts, identify patterns and suggest troubleshooting steps.

However, AI output must be validated. Sensitive data must be protected, and critical changes should still follow review and approval. AI should assist engineers, not replace accountability.

### 16. Suppose you are in a review meeting with your manager and the client. Due to a misunderstanding, your manager thinks a mistake was yours and starts shouting at you in front of the client. How would you handle this situation?

**Answer:**

I would stay calm and avoid arguing in front of the client. I would acknowledge the concern and say that I would like to clarify the facts with the timeline and supporting evidence.

After the meeting, I would speak with my manager privately, explain what happened and share the relevant ticket, logs or communication. My priority would be to resolve the issue professionally and maintain the client's confidence.

### 17. Are you willing to work from the office, or are you looking for a hybrid/work-from-home model?

**Answer:**

I am open to discussing the work model based on the role and business requirements. I understand that some activities require in-person collaboration, and I would confirm the location and attendance expectations before joining.

### 18. Are you willing to work night shifts if required?

**Answer:**

I understand that infrastructure and production support may require rotational or night-shift coverage. I am open to discussing the shift pattern, frequency and support expectations so that I can confirm the arrangement clearly.

### 19. How do you handle work pressure?

**Answer:**

I first identify the business impact and separate urgent production issues from routine work. I break the issue into smaller actions, communicate status clearly and involve the right teams early.

I avoid making risky changes under pressure. I follow the incident process, document actions and keep stakeholders updated until service is stable.

### 20. How do you prioritize your tasks?

**Answer:**

I prioritize based on business impact, severity, urgency, dependencies and deadlines. A production outage or security-critical issue takes priority over routine maintenance.

I track the work through tickets, communicate conflicts and reset priorities with the manager when multiple urgent tasks compete.

### 21. How do you motivate yourself during difficult situations?

**Answer:**

I focus on the next practical action instead of getting overwhelmed by the full problem. I break the issue into smaller steps, use evidence to troubleshoot and ask for help when required.

I also treat difficult incidents as learning opportunities and document what can be improved after the issue is resolved.

### 22. What are your expectations from this role? (Not compensation-related.)

**Answer:**

I am looking for a role where I can contribute to cloud infrastructure, automation, CI/CD and secure application delivery. I would like clear ownership, collaboration with development and security teams, and opportunities to solve meaningful production and platform challenges.

### 23. How long do you plan to stay with Accenture if selected?

**Answer:**

I am looking for a long-term opportunity where I can contribute, keep learning and grow with the organization. My intention would be to build expertise in the role and take on increasing responsibility rather than treat it as a short-term move.

### 24. Have you completed any professional certifications?

**Answer:**

Yes. I have RHCSA and Microsoft Azure Fundamentals. I also cleared the AWS Certified Solutions Architect – Associate (SAA-C03) exam on 21 November 2026.

### 25. Why are you looking for a job change?

**Answer:**

I am looking for the next step in my career, with stronger opportunities to work on cloud engineering, DevOps automation, CI/CD and platform reliability. I want to use my current infrastructure experience while taking on broader engineering responsibilities and solving more complex technical problems.

### 26. Do you have any questions for me?

**Answer:**

Yes. I would like to know what the first six months would look like for this role. What are the main platforms and security tools the team uses, and what are the most important challenges the selected person is expected to address?

---

# ROUND 3 – CLIENT TECHNICAL ROUND 1

### 1. Give a brief introduction about yourself and explain your current project.

**Answer:**

I’m a DevOps Engineer with 5+ years of experience in AWS infrastructure operations, enterprise Linux and production application delivery. At TCS, I work as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My resume covers AWS services, Terraform, CloudFormation, Jenkins, GitLab CI/CD, Docker, Kubernetes, monitoring and Python/Bash automation.

The resume does not name a specific client or project. I would explain the real application architecture and my individual responsibilities using details from my current assignment.

### 2. Explain your complete CI/CD pipeline and deployment workflow integrated with Jenkins and GitLab.

**Answer:**

For a banking example, take a Java payment API. A developer pushes code to GitLab and raises a merge request. After review and approval, Jenkins can execute the build and deployment stages.

The flow is:

1. Pull the approved source code.
2. Install dependencies and build the Java payment API with Maven.
3. Run unit tests and quality checks.
4. Run the configured security and dependency checks, including checks for vulnerable libraries used by the payment API.
5. Package the build output and store it in the approved artifact repository.
6. Deploy the approved build to the test environment, then to production after the required change approval.
7. Run health checks and a safe test transaction to validate the payment flow without using real customer funds.
8. Monitor the release and roll back if validation fails.

My resume confirms build and deployment workflows using Git, Maven, Jenkins and GitLab for Java, Python and Node.js applications. I would describe the exact stages, scanner products and deployment targets only if they were part of the pipeline I actually handled.

### 3. Which cloud platform are you more confident in-AWS or Azure?

**Answer:**

I am more confident in AWS. My resume gives detailed AWS services and responsibilities, including EC2, VPC, IAM, S3, EBS, load balancing, Auto Scaling, EKS, ECS, Lambda and CloudWatch.

I also hold Microsoft Azure Fundamentals, so I understand Azure core concepts. However, my resume does not show the same level of hands-on Azure project detail as AWS.

### 4. What is your Kubernetes experience? Which areas have you worked on?

**Answer:**

My resume lists Kubernetes across EKS, GKE and Minikube, along with Docker and Helm. It also describes application packaging and deployment support.

I can explain Kubernetes architecture, Deployments, Pods, Services, ConfigMaps, Secrets, Ingress, resource requests and limits, probes and rollout troubleshooting. I would separate the concepts I have practised from production tasks I have personally performed.

### 5. Why did you configure a secure VPN tunnel between on-premises infrastructure and Azure AKS?

**Answer:**

A site-to-site VPN is used to create an encrypted connection between an on-premises network and a cloud virtual network. It allows approved systems to communicate over private IP ranges instead of exposing internal services publicly.

For an AKS design, the VPN normally connects the on-premises network to the Azure virtual network where the AKS cluster and its supporting resources are deployed. Routes, network security rules and DNS must also be configured. I can explain this architecture, but my resume does not confirm that I personally configured an on-premises-to-AKS VPN.

### 6. How do you establish a Site-to-Site VPN connection between an on-premises network and Azure? Explain the configuration steps.

**Answer:**

At a high level:

1. Create or identify the Azure virtual network and address ranges.
2. Create the Azure VPN Gateway in its required GatewaySubnet.
3. Create a Local Network Gateway with the on-premises public IP and on-premises address ranges.
4. Create the site-to-site VPN connection and configure a strong shared key or the supported authentication method.
5. Configure the matching VPN device at the on-premises side.
6. Set up routing, verify non-overlapping address ranges and allow only required traffic.
7. Check tunnel status and test connectivity between approved private endpoints.
8. Enable monitoring and alerting for tunnel health.

The exact configuration depends on the on-premises VPN device, routing model and Azure network design.

### 7. Which VPN tunneling mechanism did you use (Full Tunnel vs Split Tunnel)? Did you configure it yourself?

**Answer:**

Full tunnel routes all client traffic through the VPN. Split tunnel sends only traffic for selected corporate or cloud networks through the VPN, while other internet traffic uses the local connection.

The right choice depends on security policy, bandwidth and user access requirements. My resume does not confirm that I configured either mode for the Azure VPN scenario, so I would explain the difference and be transparent about my actual involvement.

### 8. What is the difference between SAST and DAST?

**Answer:**

SAST checks source code or compiled code without running the application. It can identify insecure coding patterns early in the development process.

DAST tests a running application from the outside by sending requests and observing its responses. SAST finds code-level issues; DAST can find runtime issues such as insecure configurations or input-handling problems. They complement each other.

### 9. How do you handle vulnerable package/library updates? How do you report them to developers and ensure remediation?

**Answer:**

I identify the affected package, version, severity and available fixed version. I share the finding with the development owner through the agreed ticket or merge-request process, including the vulnerability details and recommended upgrade.

The developer updates the dependency and runs tests. The pipeline scans the updated build again. I track the ticket until the finding is resolved, or until a time-bound exception is approved with an owner and documented risk.

### 10. Assume a Microsoft account is compromised and login attempts are coming continuously from Europe while the actual user is in India. As a Security Engineer, how would you handle this incident?

**Answer:**

I would treat it as a possible account compromise and follow the incident-response process.

1. **Contain:** block or restrict suspicious sign-in activity and revoke active sessions or tokens where appropriate.
2. **Verify identity:** contact the user through a trusted channel and confirm whether the activity is legitimate.
3. **Secure account:** reset the password, enforce MFA and review authentication methods.
4. **Investigate:** check sign-in logs, source IPs, devices, application consent and any unusual activity after login.
5. **Limit access:** apply conditional access, location-based restrictions or IP restrictions where policy supports them.
6. **Recover and monitor:** restore access safely, monitor for repeat attempts and document the incident.

I would preserve logs and coordinate with the identity/security team instead of relying on geolocation alone.

#### Follow-up discussion:

- **Password reset:** reset credentials through the approved identity process and revoke existing sessions if compromise is suspected.
- **MFA:** require MFA and review whether any authentication method was added by the attacker.
- **Firewall policies:** block clearly malicious sources where appropriate, without disrupting legitimate users.
- **IP restrictions:** use approved trusted IP ranges when the business model supports them.
- **Geo-location restrictions:** apply conditional access based on risk and business requirements; location alone is not conclusive proof of compromise.

### 11. What is the Kubernetes Control Plane?

**Answer:**

The Kubernetes control plane manages the cluster and makes decisions about the desired state of workloads.

Its main components include the API server, scheduler, controller manager and etcd. The API server is the entry point for cluster requests. The scheduler selects nodes for Pods, controllers continuously reconcile actual state with desired state, and etcd stores cluster data.

### 12. What is etcd in Kubernetes?

**Answer:**

etcd is Kubernetes' distributed key-value store. It stores cluster state and configuration, including information about resources such as Pods, Deployments and Services.

The API server reads and writes cluster data in etcd. Because it is critical to the cluster, it needs secure access, backups and a tested restore process.

### 13. Have you worked with Kong Ingress Controller?

**Answer:**

Kong Ingress Controller integrates Kong with Kubernetes and manages Kong routing configuration from Kubernetes resources. It can route external requests to services and support features such as authentication, rate limiting and observability through Kong plugins.

Kong is not listed in my resume, so I would not claim production implementation. I can explain how it works and compare it with the Kubernetes ingress approach I have studied or used.

### 14. How do you collect Azure audit logs and security logs from Azure resources into Microsoft Sentinel?

**Answer:**

The standard high-level flow is:

1. Create or select a Log Analytics Workspace.
2. Enable the required diagnostic settings on supported Azure resources.
3. Send platform and audit logs to the workspace.
4. Enable the relevant Microsoft Sentinel data connectors.
5. Verify that events are arriving and query them in the workspace.
6. Create analytics rules, incidents, workbooks and alerts as required.

The exact log categories depend on the resource. Microsoft Sentinel is not listed in my resume, so this is an explanation of the design, not a claim of hands-on configuration.

#### Expected discussion:

- **Diagnostic Settings:** selects which resource logs and metrics are exported and where they are sent.
- **Log Analytics Workspace:** central workspace where supported log data is stored and queried.
- **Microsoft Sentinel:** cloud-native SIEM and SOAR service that uses connected data for detection, investigation and response.

### 15. Have you set up an open-source Kubernetes monitoring stack yourself? Explain your experience.

**Answer:**

My resume lists Prometheus and Grafana, as well as CloudWatch and Nagios. Prometheus collects and stores time-series metrics, while Grafana visualizes those metrics in dashboards.

For Kubernetes, a common monitoring design collects cluster and workload metrics, sets alert rules for conditions such as high CPU, memory pressure or unavailable replicas, and displays service health in Grafana. I would be precise about whether I installed and maintained the full stack myself or used an existing setup.

### 16. Where have you implemented Quality Gates? Have you configured Quality Gates or security policies at the GitHub repository level?

**Answer:**

A quality gate is a rule that must pass before code can be merged or released. It may check test results, code quality, vulnerability severity, dependency risk or required approvals.

At repository level, I would use protected branches, required pull-request reviews, required status checks and restricted bypass permissions. My resume lists GitHub and CI/CD tools, but does not specifically confirm hands-on administration of GitHub security policies or a SonarQube quality gate. I would explain only the controls I have configured personally.

### 17. What is GitHub Advanced Security? Which security features are available?

**Answer:**

GitHub Advanced Security is a set of security capabilities integrated with GitHub repositories and development workflows. Important features include CodeQL code scanning, secret scanning and dependency review. Dependabot can also help identify and update vulnerable dependencies, depending on the repository and plan.

These features help detect problems during development. GitHub Advanced Security is not listed in my resume, so I would describe the capabilities without claiming I administered the product.

### 18. How would you integrate SonarQube analysis into GitHub Pull Requests?

**Answer:**

At a high level, I would:

1. Configure the project in SonarQube and create a suitably scoped token.
2. Store the token as a protected repository or organization secret.
3. Add a CI workflow that checks out the pull-request code and runs the required build.
4. Run SonarQube analysis with the correct project and pull-request parameters.
5. Publish the analysis result and wait for the Quality Gate.
6. Configure the workflow status as a required check before merge.

I would protect the token, avoid printing it in logs and use a supported scanner integration. SonarQube is not listed in my resume, so this is the implementation approach I would propose rather than a claim of prior setup.

### 19. What are the best practices for designing reusable Terraform modules?

**Answer:**

A reusable module should have one clear responsibility and a simple interface. I would use meaningful input variables, outputs, validation, sensible defaults and consistent naming.

I would avoid hard-coding environment-specific values, document required inputs and outputs, pin provider versions where appropriate, and add examples and tests. The module should be small enough to understand and reusable across environments.

### 20. How do you version Terraform modules?

**Answer:**

I would use semantic versioning and Git tags. A patch version contains backward-compatible fixes, a minor version adds backward-compatible functionality, and a major version signals breaking changes.

For example, a consumer can pin a module to a stable release tag rather than using an unpinned branch. This makes infrastructure changes more predictable.

### 21. How do you safely release a new version of a Terraform module that contains breaking changes?

**Answer:**

I would release the breaking change as a new major version and keep the older version available. I would document the changes, required input updates and migration steps.

Before wider adoption, I would test the new version in a non-production environment, review the Terraform plan and validate the resulting infrastructure. Consumers should upgrade in a controlled way rather than being forced onto the new version.

### 22. How do you deprecate older Terraform modules without affecting existing consumers?

**Answer:**

I would first identify which teams and environments consume the older module. Then I would mark it as deprecated, document the recommended version and migration guide, and communicate a reasonable support timeline.

I would not remove the old version immediately. Existing consumers should continue to work while they plan and test their upgrade.

### 23. Have you implemented Terraform security policies? Which IaC security scanning tools have you used?

**Answer:**

My resume confirms Terraform, CloudFormation, Ansible and AWS security services, but it does not name an IaC security scanner or policy-as-code product. I would not claim a scanner implementation without that experience.

For a proposed control, I would run validation and security checks on infrastructure code during pull requests, look for public storage, overly broad IAM policies, open security groups and unencrypted resources, and block critical findings before apply. Tools can include Checkov, tfsec or cloud-provider policy controls, depending on the environment.

### 24. Explain how you integrated security tools like Fortify, SonarQube, Trivy, Sonatype, etc., into Jenkins CI/CD pipelines.

**Answer:**

I would explain the integration as a pipeline design rather than claim that I configured all these products. The stages would be:

1. Build the source and run unit tests.
2. Run SAST with an approved code-scanning tool.
3. Run SCA to check third-party dependencies.
4. Scan the container image for operating-system and package vulnerabilities.
5. Publish the results and apply severity-based quality gates.
6. Store approved artifacts and allow deployment only after required checks pass.

Fortify, SonarQube, Trivy and Sonatype are not listed in my resume. I would be transparent if asked which ones I personally used.

### 25. What is the difference between count and for_each in Terraform?

**Answer:**

Both create multiple instances of a resource.

- **count** uses a number and creates indexed instances such as instance 0 and instance 1.
- **for_each** uses a map or set and creates instances identified by stable keys.

I use count when the instances are nearly identical and a number is enough. I prefer for_each when each instance has a meaningful key, because it makes resource identity easier to manage when the collection changes.

### 26. How do you securely manage secrets in Terraform?

**Answer:**

I avoid hard-coding secrets in Terraform files or committing them to Git. I use a secure secret store, restricted IAM permissions and encrypted remote state.

I also remember that marking a variable as sensitive mainly controls display; it does not automatically remove the value from state. State access must therefore be protected, and secrets should be rotated if exposed.

### 27. Which Terraform modules have you created? Give examples.

**Answer:**

My resume lists Terraform experience but does not identify specific self-created modules. I would name only modules I have actually built.

As an example of a reusable design, a team could create modules for a VPC, security groups, EC2 instances or an EKS cluster. Each module would expose inputs such as CIDR ranges or instance configuration and outputs such as IDs and endpoints. I would label this as a design example unless it matches my actual work.

### 28. What variable types are available in Terraform?

**Answer:**

Common Terraform variable types include string, number, bool, list, set, map, tuple and object. There is also the any type for cases where the type is intentionally not fixed.

For example, a region can be a string, an instance count a number, an enable flag a bool, and environment-specific key-value settings a map.

### 29. Explain the standard Terraform project/file structure.

**Answer:**

A simple Terraform root module usually contains:

- main.tf for resources and module calls.
- variables.tf for input variables.
- outputs.tf for values returned from the configuration.
- versions.tf or provider.tf for Terraform and provider requirements.
- terraform.tfvars for environment-specific input values, kept out of Git if it contains sensitive data.
- A README for usage and dependencies.

For larger environments, I would separate reusable modules from environment-specific root configurations.

### 30. Which Terraform variable type is used for key-value data?

**Answer:**

A map is used for key-value data where the values share the same type. For example, a map of strings can store environment names and their corresponding instance sizes.

An object is suitable when the values have named attributes with different types.

### 31. How have you used Python for automation? Give real project examples.

**Answer:**

My resume lists Python and Bash for operational automation. I would describe only the scripts I have personally written, including the task, input, output and how the script handles errors.

A simple example of an automation use case is calling an API to collect operational information, checking the response and writing a result for reporting. I would not invent a production project or claim a measured time saving without supporting evidence.

### 32. When calling REST APIs using Python, which library did you use? Which HTTP status codes are commonly returned?

**Answer:**

A common Python library for REST calls is requests. I would send the request with the required authentication and timeout, check the response status and handle errors before processing the response body.

Common status codes are 200 OK, 201 Created, 202 Accepted, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests, and 500, 502, 503 and 504 for server or gateway errors.

My resume lists Python, but it does not specify a particular API library. I would name the library I actually used if asked about a real script.

### 33. How do you manage Terraform state files?

**Answer:**

For team use, I would keep state in a remote backend rather than on an individual laptop. For AWS, an S3 backend can provide centralized storage, encryption, versioning and restricted access.

I would enable state locking using the mechanism supported by the Terraform version, avoid manual state edits, review plans before apply and keep state access auditable. The state file should never be committed to source control.

### 34. What happens if the Terraform state file is accidentally deleted?

**Answer:**

Terraform loses its record of the resources it manages. The real infrastructure may still exist, but Terraform may no longer know that those resources belong to the configuration.

I would stop further applies, restore the state from backend versioning or a verified backup, and confirm that it matches the actual infrastructure. If no valid backup exists, I would carefully import existing resources and validate the plan before making changes. I would not run apply blindly because Terraform could attempt to recreate existing resources.

### 35. How do you organize Terraform code for multiple environments? Explain your Git branching strategy.

**Answer:**

I would keep reusable modules separate from environment-specific configurations. Each environment would have its own state and input values, so a change to development does not accidentally affect production.

For Git, developers would work on feature branches, raise pull requests, complete reviews and checks, and merge approved changes. The deployment workflow would promote changes through development, staging and production with environment approvals. The exact branching model should match the team's release process.

### 36. What GitHub security policies or branch protection rules have you implemented?

**Answer:**

My resume lists GitHub and related CI/CD tools, but it does not enumerate specific repository security policies I personally administered. I would describe only the rules I have configured.

A secure recommended setup includes restricting direct pushes to protected branches, requiring pull requests, enforcing reviewer approval, requiring CI status checks, limiting force pushes and deletion, and controlling who can bypass rules.

### 37. What is GitHub Branch Protection? Why is it important?

**Answer:**

Branch protection applies rules to important branches such as main. It can require pull requests, reviews and successful status checks, and can restrict force pushes or deletion.

It reduces the chance of unreviewed or failing code reaching the main branch and provides a controlled audit trail for changes.

### 38. Have you worked with JFrog Artifactory?

**Answer:**

JFrog Artifactory is an artifact repository that stores and manages build outputs such as Maven packages, npm packages and container images. It supports controlled artifact promotion and integration with CI/CD pipelines.

It is not listed in my resume, so I would be clear that I understand its purpose but would not claim hands-on administration unless I have actually used it.

### 39. Are you currently working? What is your notice period? Are you willing to relocate to Hyderabad?

**Answer:**

I am currently employed with TCS. My resume states that I am serving notice period with one month remaining. I would confirm my exact last working day at the time of the interview.

My resume lists Pune as my location. I would discuss relocation to Hyderabad openly and confirm the expected joining location and timeline.

---

# ROUND 4 – CLIENT TECHNICAL ROUND 2 (DEUTSCHE BÖRSE)

### 1. Introduce yourself and explain your DevSecOps experience.

**Answer:**

I’m a DevOps Engineer with 5+ years of experience in AWS infrastructure operations, enterprise Linux and production application delivery. At TCS, my role is AWS Dev Operations Engineer in Cloud Infrastructure Operations. My resume lists AWS, Terraform, CloudFormation, Jenkins, GitLab CI/CD, Docker, Kubernetes, monitoring and automation with Python and Bash.

I understand how to incorporate security into infrastructure and delivery workflows through IAM least privilege, secret management, code and dependency checks, container scanning and deployment approvals. I would distinguish this knowledge from direct hands-on use of individual scanners that are not listed in my resume.

### 2. How many Jenkins pipelines are you currently responsible for?
- How many applications are onboarded?
- Are they CI pipelines or complete CI/CD pipelines?

**Answer:**

My resume confirms that I work with Jenkins and GitLab build and deployment workflows for Java, Python and Node.js applications. It does not provide a Jenkins pipeline count or application onboarding count, so I would confirm the actual numbers from my current assignment rather than guess.

I would explain whether each workflow handles only build and test or also artifact publishing and deployment. I would also clarify which pipelines I own, maintain or support.

### 3. Tell us about your current team structure.
- How many people are in your team?
- What technologies do you use?
- What environments do you manage?
- How are applications deployed?

**Answer:**

I would describe the actual team size and roles from my current assignment. My resume supports the technologies I work with, including AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab CI/CD, Maven, Docker, Kubernetes, Helm, CloudWatch, Prometheus and Grafana.

I would explain the real environments I support and the team's deployment flow, including build, validation, artifact handling, release approvals, deployment and monitoring. Team size and environment counts are not stated in my resume and should not be guessed.

### 4. What exactly is your role in the team?
- Do you build pipelines from scratch?
- Do you improve existing pipelines?
- Are you responsible for security integration?
- Are you more of an architect or an implementation engineer?

**Answer:**

My resume identifies my role as AWS Dev Operations Engineer in Cloud Infrastructure Operations. It supports work with AWS infrastructure operations, build and deployment workflows, infrastructure as code, containers, monitoring and production application delivery.

I would describe the actual split between creating pipelines, maintaining existing workflows and supporting security controls based on my assignment. I would position myself according to the work I perform rather than claim to be the architect if I am primarily implementing and operating the solutions.

### 5. If you were asked to build a secure CI/CD pipeline from scratch, what are the mandatory components and security controls you would implement?

**Answer:**

I would design the pipeline in stages:

1. **Source control:** protected branches, pull requests, mandatory reviews and signed or verified commits where required.
2. **Identity and secrets:** short-lived credentials, least-privilege access and a managed secrets store.
3. **Build:** isolated runners, pinned dependencies and reproducible build steps.
4. **Quality and security:** unit tests, SAST, SCA, secret scanning, container scanning and infrastructure-as-code checks.
5. **Artifact handling:** store versioned artifacts in a controlled repository and verify their integrity.
6. **Release:** environment approvals, restricted deployment identities and controlled rollout.
7. **Audit and monitoring:** retain pipeline logs, track changes, alert on failures and review access.

I would set severity-based gates so critical issues block release, while exceptions require approval, an owner and an expiry date.

### 6. Why did your organization choose a Hybrid Cloud architecture (On-Prem + Cloud) instead of a fully cloud-native architecture?

**Answer:**

A hybrid architecture is commonly selected when an organization must keep some systems on-premises while using cloud services for other workloads. Reasons can include legacy application dependencies, data residency, regulatory controls, latency, existing investments or a gradual migration strategy.

I cannot attribute those reasons to my current organization because my resume does not document a specific hybrid architecture or its decision history. I would explain the actual business drivers only if they apply to the client environment discussed.

### 7. What were the key business and security drivers behind selecting this hybrid architecture?

**Answer:**

Typical business drivers include migration flexibility, integration with existing systems, cloud adoption in phases, cost planning and latency. Security drivers can include controlled data placement, private connectivity, centralized identity, network segmentation and consistent audit controls.

The final decision depends on the organization's regulatory and application requirements. I would not claim these were the actual drivers for my project without confirmation.

### 8. You mentioned using an NGINX Gateway in the DMZ. What security threats does this architecture mitigate?

**Answer:**

An NGINX gateway in a DMZ can act as a controlled entry point between external clients and internal application services. It can terminate TLS, route approved requests, apply access rules and help prevent direct exposure of backend systems.

It can reduce exposure to unauthorized access and limit the paths available to an attacker. It does not by itself prevent every application attack; secure configuration, patching, authentication, rate limiting, WAF controls and backend network restrictions are also important.

My resume does not confirm that I implemented an NGINX gateway in a DMZ, so I would explain the design without claiming it as my project.

### 9. Imagine developers complain that integrating SAST, SCA, and Secret Scanning introduces many false positives and significantly increases build time. How would you balance security with developer productivity and pipeline performance?

**Answer:**

First, I would measure which scan is adding the most time and review the false positives with developers and security teams. I would tune rules carefully, suppress only verified false positives with documented reasons, and avoid repeatedly scanning unchanged components where safe caching is available.

Independent scans can run in parallel. Fast checks can run on every pull request, while deeper scans can run at suitable later stages or on a schedule, based on risk and policy. Critical findings must still block release. Any exception should be approved, time-bound and auditable.

### 10. What ticketing or incident management tool are you currently using?

**Answer:**

My resume lists ServiceNow and JIRA. ServiceNow is used for operational processes such as incidents and changes, while JIRA can track stories, tasks, defects and engineering work. I would clarify which tool my current team uses for each workflow.

### 11. Suppose a major production/security incident occurs. Walk us through your complete incident handling process.
- Initial response
- Impact analysis
- Stakeholder communication
- Root Cause Analysis (RCA)
- Resolution
- Documentation
- Postmortem
- Preventive actions

**Answer:**

I follow a structured process:

1. **Initial response:** acknowledge the incident, establish severity and assign an incident owner.
2. **Impact analysis:** identify affected services, users, systems, data and business functions.
3. **Stakeholder communication:** provide clear updates, impact, actions and next update time.
4. **Containment:** isolate affected resources or stop risky changes while preserving evidence.
5. **Resolution:** restore service using an approved fix or rollback and validate recovery.
6. **RCA:** examine logs, metrics, changes and timelines to identify the technical and process causes.
7. **Documentation and postmortem:** record impact, timeline, decisions and lessons without blaming individuals.
8. **Prevention:** assign owners and deadlines for corrective actions, then track them to completion.

For a security incident, I would also involve the security team and preserve relevant evidence and audit logs.

### 12. Can you explain a real production incident that happened in your current company?
- What was the issue?
- How did you investigate it?
- What actions did you take?
- What was the final outcome?

**Answer:**

I would use a real incident from my current assignment and structure it as situation, investigation, action and result. I would explain the symptoms, business impact, evidence checked, my individual contribution, recovery steps and what was changed to prevent recurrence.

My resume does not describe a specific incident, so I should select one from my actual experience rather than invent a production event or outcome. A good example should include a genuine technical detail such as a failed deployment, resource issue, permission problem or service-health alert, if that is what happened.

### 13. Why didn't you consider parallel execution of security scans from the beginning?

**Answer:**

I would first check whether the scans are independent and whether parallel execution is supported by the tools and runner capacity. Parallel execution can reduce total pipeline duration, but it can also increase resource usage and complicate debugging.

If it is safe, I would run independent scans in parallel and keep required quality gates. I would validate the improvement with pipeline timing and ensure no security control was removed.

### 14. Are you and your team responsible for the infrastructure, CI/CD pipelines, security scanners, and their configurations?

**Answer:**

Responsibility depends on the team's operating model. In some organizations, platform teams own infrastructure and pipeline templates, security teams define policies and approve exceptions, and application teams own application-specific changes.

I would explain the actual RACI or ownership model in my current assignment. My resume confirms experience across infrastructure, CI/CD and monitoring technologies, but it does not define ownership of a security-scanner platform.

### 15. Since you have control over scanner configurations, how do you ensure PCI-DSS compliance while modifying or disabling certain scans?
- What can be bypassed?
- What cannot be bypassed?
- How do business exceptions work?

**Answer:**

I would not disable a required PCI-DSS control just to make a pipeline pass. First, I would confirm the applicable requirement with the security and compliance teams and understand whether the finding is a false positive, a risk accepted by policy, or a genuine vulnerability.

A scan may be tuned or a specific finding may receive an approved, documented exception if the organization's policy and compliance obligations allow it. Required controls cannot be bypassed without formal authorization. The exception should include the reason, affected system, compensating controls, risk owner, approver, expiry date and remediation plan.

The exact PCI-DSS control mapping must be validated by the organization's compliance owner; I would not make that determination independently.

### 16. What security and compliance requirements must be implemented in a Source Code Repository like GitLab?

**Answer:**

I would consider:

- Role-based access control and least privilege.
- SSO and MFA.
- Protected branches and tags.
- Mandatory merge-request reviews and approvals.
- Required CI checks and quality gates.
- Secret detection and dependency vulnerability checks.
- Audit logs and controlled retention.
- Restricted runner and deployment permissions.
- Secure variables and environment-specific access.
- Repository ownership, backup and offboarding processes.

The exact controls depend on the organization's risk, regulatory requirements and GitLab edition.

### 17. How would you technically implement those security controls in GitLab?
- RBAC
- MFA/SSO
- Branch Protection
- Merge Request approvals
- Quality Gates
- Secret Management
- Audit Logging
- Pipeline enforcement

**Answer:**

I would implement the controls as follows:

- **RBAC:** assign users to the minimum required project or group roles; review access periodically.
- **MFA/SSO:** integrate the approved identity provider and enforce MFA through the organization's identity policy.
- **Branch Protection:** protect main and release branches, restrict direct pushes and prevent unauthorized force pushes or deletion.
- **Merge Request approvals:** require reviewers and block merging until required approvals and status checks pass.
- **Quality Gates:** add test, code-quality and security scan jobs; make required jobs a merge condition.
- **Secret Management:** use protected and masked CI/CD variables or an external secrets manager; never commit credentials.
- **Audit Logging:** enable and retain the supported audit events, and restrict access to the logs.
- **Pipeline enforcement:** use centrally controlled templates or policy checks, restrict runner permissions and require approval for production deployment.

I would test the controls with a sample project and verify that an unauthorized push, missing approval or failed required check is actually blocked. The exact GitLab settings vary by edition and organization policy.

### 18. Do you have any questions for us?

**Answer:**

Thank you. I would like to understand how the team is structured across DevOps, platform engineering and security. Which parts of the CI/CD and security platform would this role own directly, and what are the key outcomes expected during the first three to six months?

---

## Final interview reminders

1. Keep the introduction consistent with the V8 resume: DevOps Engineer, 5+ years, TCS, AWS Dev Operations Engineer.
2. AWS is the strongest documented cloud platform. Do not overstate Azure or GCP project experience.
3. Do not invent client names, project names, team sizes, pipeline counts, application counts, incidents or previous employers.
4. Fortify, SonarQube, Trivy, Sonatype, JFrog Artifactory, Microsoft Sentinel, Kong, Azure AKS and GitHub Advanced Security are not confirmed hands-on tools in V8. Explain their concepts or proposed designs honestly.
5. In scenario questions, explain the sequence: assess impact, contain, investigate, communicate, restore, validate and prevent recurrence.
6. Use a real example from your own assignment when asked for a production incident or implementation. State exactly what you did and what other teams owned.

---

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
