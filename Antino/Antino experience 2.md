# Antino – Interview Experience 2

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

> **Preparation note:** Round 1 contains the exact 22 questions supplied. Their wording is preserved. Round 2 was attended using an office laptop, so exact questions were not recorded; the topic list is preserved as topics and is not converted into invented interviewer questions. Candidate-specific answers are aligned to **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**. Architecture and security designs are presented as interview approaches, not as claims of implementation unless confirmed by the resume.

## Candidate profile to use

- **Role:** AWS Dev Operations Engineer – Cloud Infrastructure Operations at Tata Consultancy Services (TCS).
- **Experience:** 5+ years in AWS infrastructure operations, enterprise Linux operations and production application delivery.
- **Strongest documented cloud platform:** AWS. The resume lists EC2, VPC, IAM, S3, EBS, ELB/ALB, Auto Scaling, EKS, ECS, Lambda, Route 53, CloudWatch, AMIs, NAT and security groups.
- **Infrastructure and delivery:** Terraform, CloudFormation, Ansible, Git, GitHub, GitHub Actions, Jenkins, GitLab CI/CD, AWS CodePipeline, Maven, Docker, Kubernetes (EKS, GKE, Minikube) and Helm.
- **Observability and security:** CloudWatch, Prometheus, Grafana, Nagios, Splunk, Kibana, IAM, least privilege, MFA, Secrets Manager, KMS, GuardDuty, WAF and Security Hub.
- **Automation / operating systems:** Python, Bash, cron, RHEL, SUSE, CentOS 7, Ubuntu, Solaris and HP-UX.
- **Certifications:** AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.
- **Important boundaries:** The resume does not confirm hands-on use of SonarQube, Checkmarx, Semgrep, Trivy, Jaeger, OpenTelemetry, or a formal SBOM platform. It lists Kubernetes, Docker and AWS, but does not describe a specific DDoS architecture or a complete production Kubernetes security implementation. Do not claim specific scanner configuration, cluster count, pipeline count or ownership unless independently true.

---

# ROUND 1 – TECHNICAL

### 1. Introduce yourself.

**Answer:**

I’m a DevOps Engineer with 5+ years of experience in AWS infrastructure operations, enterprise Linux and production application delivery. I work at Tata Consultancy Services as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My experience includes AWS services such as EC2, VPC, IAM, S3, EBS, EKS, ECS, Lambda and CloudWatch, along with Terraform, CloudFormation, Jenkins, GitLab CI/CD, Docker and Kubernetes. I also use Python and Bash for operational automation and monitoring tools such as Prometheus, Grafana and Nagios. I hold RHCSA and Azure Fundamentals certifications, and I cleared the AWS Solutions Architect Associate exam. My current project is in the banking domain, where secure and reliable delivery is important for customer/account services and transaction workflows. I focus on controlled changes, protection of sensitive data, clear audit trails and service availability.

### 2. Suppose you are designing a highly available three-tier application on any cloud platform. How would you design it? Walk me through the architecture and explain the key considerations.

**Answer:**

I would use AWS for the example because it is my strongest documented cloud platform. For a banking scenario, I would design a customer-facing application with account and payment services in three tiers:

1. **Web / presentation tier:** Route 53 points customer web or mobile traffic to an Application Load Balancer. The load balancer sends requests to the application entry point across at least two Availability Zones.
2. **Application tier:** account and payment services run on EC2 Auto Scaling or EKS across multiple Availability Zones. They stay private and accept traffic only from the approved entry point. Payment requests should use idempotency controls so a retry does not create a duplicate transaction.
3. **Database tier:** account and transaction data is stored in private subnets, with Multi-AZ availability where supported. Only the required application service can connect to the database port.

I would also consider:

- Public subnets only for the internet-facing load balancer; application and database resources stay private.
- Security groups allow only the required source, destination and port.
- IAM roles provide application access to AWS services without storing long-lived keys.
- Secrets Manager and KMS protect credentials and sensitive data.
- Auto Scaling and health checks support recovery and capacity.
- CloudWatch, Prometheus and Grafana help monitor service health, latency, errors and resource usage.
- Backups, restore testing, disaster recovery, deployment strategy and recovery objectives are planned before production. I would also validate transaction status and reconciliation after recovery.

The exact design depends on traffic, RTO/RPO, data sensitivity, budget and application dependencies. This is how I would design it; I would not present it as a project I personally delivered unless it matches my actual assignment.

### 3. What is the difference between Horizontal Scaling and Vertical Scaling? How would you implement Auto Scaling in the cloud?

**Answer:**

**Vertical scaling** means increasing the capacity of one server, such as moving an EC2 instance to a larger instance type with more CPU and memory. It is simple, but there is an upper limit and it may require downtime.

**Horizontal scaling** means adding more servers or application replicas and distributing traffic between them. It improves capacity and can improve availability because the workload is not dependent on one machine.

In AWS, I would place EC2 instances in an Auto Scaling Group across multiple Availability Zones and register them behind an Application Load Balancer. I would define minimum, desired and maximum capacity, configure health checks, and use target-tracking policies such as average CPU utilisation or ALB request count per target. I would test scale-out and scale-in behaviour and set sensible cooldown or instance warm-up settings.

### 4. What is SAST? Where does it fit into your CI/CD pipeline?

**Answer:**

SAST means Static Application Security Testing. It analyses source code or compiled code without running the application to identify insecure coding patterns.

I would place it after source checkout and before the code is merged or promoted. A pull-request pipeline can run the SAST scan and publish the result. Critical findings can block the merge based on the team's security policy. This provides feedback early, when developers can fix the issue more easily.

My resume does not identify a particular SAST product, so I would explain the process without claiming that I configured a specific scanner.

### 5. How is DAST different from SAST? Where would you execute DAST in the CI/CD pipeline?

**Answer:**

SAST checks the code without running the application. DAST tests a running application from the outside by sending requests and examining its responses.

I would run DAST against a deployed test or staging environment after the application is built and deployed, but before production promotion. The environment should be close enough to production to give useful results, and test accounts and test data should be prepared.

DAST findings should be reviewed and prioritised. Critical confirmed issues should stop release according to policy. DAST complements SAST; it does not replace code or dependency scanning.

### 6. How does Pod-to-Pod communication happen in Kubernetes?

**Answer:**

Every Pod gets its own IP address from the cluster network. Kubernetes relies on a Container Network Interface (CNI) plugin to connect Pods to the cluster network.

When one Pod sends traffic to another Pod IP, the source network namespace sends the packet through its container interface. The node's networking and CNI implementation route it to the destination Pod, whether it is on the same node or another node. The destination Pod receives the packet on its own interface.

A Kubernetes Service gives a stable virtual address and DNS name when an application needs to reach a group of Pods. NetworkPolicy can restrict which Pods are allowed to communicate, if the installed CNI supports enforcement.

The exact packet path depends on the CNI implementation and cluster networking mode.

### 7. How do you scan Container Images for vulnerabilities in a CI/CD pipeline? Explain where the image scanning stage fits and what happens if vulnerabilities are found.

**Answer:**

I would build the image first and scan the exact image that is going to be published. The flow is:

1. Build the container image from a trusted base image.
2. Run the image vulnerability scan.
3. Review operating-system and application package findings.
4. Apply the agreed severity policy.
5. Push only an approved image to the registry.
6. Deploy the same immutable image digest to the environment.

If a critical vulnerability is found, I would block the release, identify the affected package and fixed version, rebuild the image and scan it again. If there is no immediate fix, any exception must be risk-approved, documented, assigned to an owner and given an expiry date.

Trivy is one tool commonly used for this purpose, but it is not listed in my resume as a confirmed hands-on tool. I would not claim I configured it unless that is accurate.

### 8. How do you handle a Merge Conflict in a shared Git branch?

**Answer:**

First, I avoid directly changing the shared branch. I fetch the latest changes and work on my own feature branch.

I merge or rebase the latest shared branch into my feature branch. If Git reports a conflict, I open the affected files, compare both changes and decide the correct final code with the other developer when necessary. I remove the conflict markers, run tests, stage the resolved files and complete the merge or rebase.

For example:

- **git fetch origin** — gets the latest remote changes.
- **git switch feature-branch** — moves to my feature branch.
- **git merge origin/main** — merges the latest main branch into my branch.
- Resolve the conflict in the editor, then run **git add [file]** and **git commit** if completing a merge.
- Run tests and push the feature branch for review.

I would not blindly choose ours or theirs because that can silently remove another developer's changes.

### 9. How would you undo a bad commit that has already been pushed to a shared branch? Which Git command would you use?

**Answer:**

For a shared branch, I would normally use **git revert**. It creates a new commit that reverses the changes from the bad commit, preserving the shared branch history.

For example, **git revert [commit-id]** creates the reversal. I would run the required tests and push the revert through the team's normal review process.

I would avoid **git reset** followed by force-push on a shared branch because it rewrites history and can disrupt other developers. Reset may be suitable on a private branch when no one else depends on that history.

### 10. What are the Three Pillars of Observability? Name them and explain each one along with a tool used for it.

**Answer:**

The three pillars are **metrics, logs and traces**. For a banking service, these help us follow a request from the customer API through account/payment services and their dependencies.

- **Metrics:** numerical measurements over time, such as CPU usage, request rate, error rate, payment success/failure counts and latency. Prometheus and CloudWatch can collect or provide metrics; Grafana can display dashboards.
- **Logs:** timestamped event records that explain what happened inside an application or system. CloudWatch Logs, Splunk and Kibana are examples of tools used to search and analyse logs.
- **Traces:** show how one request moves across services. A correlation ID helps follow a payment request through the account/payment workflow. Do not put account numbers, credentials or other sensitive customer data into trace attributes. OpenTelemetry can instrument traces, while Jaeger or Grafana Tempo can display them.

My resume lists Prometheus, Grafana, CloudWatch, Nagios, Splunk and Kibana. It does not list a distributed tracing product, so I would explain tracing as a concept unless I have separate hands-on experience.

### 11. Suppose your Production environment is down. Walk me through how you would handle the first 15 minutes of the incident.

**Answer:**

**First 0–2 minutes:** acknowledge the alert, confirm the incident and severity, and open or join the incident bridge. Identify who is coordinating the response.

**Minutes 2–5:** check what is affected: customer login, account enquiry, payment initiation or transaction status. Identify whether the issue is in the application, infrastructure, database, network or a downstream banking dependency. Check dashboards, alerts, logs and recent changes.

**Minutes 5–10:** identify the safest mitigation. If the outage started after a deployment and rollback is safe, stop the rollout and restore the last known-good version. Do not trigger blind payment retries; first establish whether in-flight transactions completed or are still pending. Follow the runbook and involve the service owner.

**Minutes 10–15:** validate recovery using health checks and a controlled test transaction. Check transaction status through the approved application process, keep stakeholders updated with impact and next steps, and record the timeline and actions.

After service is stable, I would continue root-cause analysis, document the incident and track preventive actions. My priority in the first 15 minutes is to restore service safely and communicate clearly, not to rush into a permanent fix without evidence.

### 12. How do you enforce the Principle of Least Privilege using IAM in a Cloud Environment at scale?

**Answer:**

I would give each user, application and service only the permissions required for its job.

For AWS, I would use roles and federated access instead of sharing long-lived access keys. I would create policies scoped to the required actions and resources, separate permissions for development and production, and use permission boundaries or organization-level service control policies where appropriate.

At scale, I would use centrally managed identity groups, approved role patterns, policy review and automated checks. I would also monitor activity with CloudTrail and use IAM Access Analyzer to identify unintended access. Access should be reviewed periodically and removed when it is no longer required.

My resume lists IAM, least privilege and MFA; I would describe the exact governance controls I have personally configured separately from this recommended approach.

### 13. How would you securely manage Secrets and Credentials used by CI/CD Pipelines to access Cloud Resources?

**Answer:**

I would avoid storing cloud access keys in source code or plain-text pipeline variables. The preferred approach for AWS is short-lived credentials through role assumption or workload identity federation.

For example, GitHub Actions can use OIDC to request temporary credentials for a specifically trusted AWS IAM role. For another pipeline platform, I would use its supported identity integration or a controlled role-assumption mechanism.

For application secrets, I would use AWS Secrets Manager or another approved secret store. Access should be least-privilege, secrets should not be printed in logs, and rotation and audit logging should be enabled. The pipeline role should have only the permissions needed for its deployment task.

### 14. How do you tune a SAST Tool to reduce False Positives without missing real vulnerabilities? Also explain how you handle Suppressions.

**Answer:**

I would not simply lower the scanner's sensitivity or disable rules to make the report smaller.

First, I would review the finding with the code context and understand why it was flagged. If it is a genuine issue, it should be fixed. If it is a false positive, I would document why the rule does not apply and ask the appropriate reviewer or security owner to approve the suppression.

I would keep suppressions narrow, tied to a specific finding or code location, with a reason, owner, ticket and review or expiry date. I would avoid global exclusions and periodically recheck suppressions when the code or scanner rules change. Critical findings should still be reviewed and release gates should remain enforced.

### 15. Compare SonarQube, Checkmarx, and Semgrep. Explain their differences, strengths, limitations, and use cases.

**Answer:**

All three can support static analysis, but their focus and operating models differ.

- **SonarQube:** commonly used for code quality, maintainability, bugs and security-related static analysis. Its Quality Gate can be connected to pull requests and CI pipelines. It is useful when teams want consistent code-quality checks. The result depends on language support, rules and configuration; it is not a replacement for all security testing.
- **Checkmarx:** an application security testing platform with SAST capabilities and broader application-security offerings depending on the product and setup. It is useful for organisations that need security-focused code analysis and central policy/reporting. Scans can require tuning and may take time on large codebases.
- **Semgrep:** a code-analysis tool based on configurable rules and patterns, including security rules. It is useful for fast feedback, custom organisation rules and targeted checks. Results depend on rule quality and coverage; it should not be treated as a guarantee that all vulnerabilities will be found.

I would choose based on language support, required security coverage, integration, scan time, reporting, false-positive rate and licensing. These products are not listed in my resume as tools I have used hands-on, so I would compare their capabilities without claiming prior implementation.

### 16. What are the limitations of DAST, and how do you compensate for those limitations?

**Answer:**

DAST tests a running application, so it can only test what it can reach and exercise. It may miss hidden code paths, untested APIs, authenticated areas, business-logic flaws and issues that require special user roles or data. It can also produce false positives and usually gives less code-level detail about the root cause.

I would compensate by:

- Providing authenticated test accounts and suitable test data.
- Including API specifications and important user journeys in the test scope.
- Running SAST and SCA as complementary checks.
- Adding manual penetration testing for high-risk workflows.
- Reviewing findings with developers and confirming them before closure.
- Running tests in a safe non-production environment with realistic configuration.

DAST is one layer in application security, not a complete security solution.

### 17. Walk me through your End-to-End Vulnerability Management Lifecycle. Also explain your role and responsibilities throughout the process.

**Answer:**

I would manage the lifecycle in these steps:

1. **Discover:** collect findings from approved scanners, cloud security services, dependency checks and incident reports.
2. **Validate:** confirm the affected asset, package, version and whether the finding applies.
3. **Prioritise:** consider severity, exploit availability, internet exposure, business criticality and compensating controls, not just the scanner score.
4. **Assign:** create a ticket with evidence, owner, target date and recommended remediation.
5. **Remediate:** patch the operating system or package, update the dependency, rebuild the image or correct the configuration.
6. **Validate:** rescan or retest to confirm that the issue is fixed.
7. **Exception handling:** when a fix cannot be applied immediately, obtain a documented risk approval with an owner, compensating controls and expiry date.
8. **Report and improve:** track overdue critical findings, recurring issues and remediation trends.

My role would be to investigate infrastructure-related findings, coordinate with application and security owners, support approved fixes, validate the result and maintain clear ticket updates. My resume confirms cloud infrastructure, operations, monitoring and security technologies, but does not describe ownership of a formal enterprise vulnerability-management programme. I would be clear about that distinction.

### 18. How would you secure a Kubernetes Cluster against common Attack Vectors?

**Answer:**

I would secure the cluster in layers:

- **API and identity:** restrict API endpoint access, use strong authentication, RBAC and least-privilege service accounts.
- **Network:** use private cluster access where suitable, restrict node and control-plane paths, and apply NetworkPolicy between workloads.
- **Pods:** follow Pod Security Standards, avoid privileged containers, run as non-root, drop unnecessary Linux capabilities and use read-only filesystems where possible.
- **Secrets:** avoid hard-coded credentials, restrict Secret access and enable encryption at rest using the supported KMS integration.
- **Images:** use trusted and minimal images, scan them, pin versions or digests, and prevent unapproved images from running.
- **Admission controls:** enforce approved security policies before workloads are admitted.
- **Patching:** keep Kubernetes versions, nodes, add-ons and images supported and patched.
- **Monitoring:** collect audit logs and workload events, alert on unusual activity and review access regularly.

I would also test backup and recovery procedures. The exact controls depend on whether the cluster is EKS, GKE or self-managed and on the organisation's security requirements.

### 19. What are the Image Security Best Practices you enforce for Docker/Container Images?

**Answer:**

I would follow these practices:

1. Use trusted, maintained and minimal base images.
2. Pin base images and dependencies to known versions or digests.
3. Use multi-stage builds so build tools do not remain in the final image.
4. Run the container as a non-root user.
5. Do not copy passwords, API keys or certificates into the image.
6. Keep the image updated and scan OS and application packages for vulnerabilities.
7. Generate and retain an SBOM where required.
8. Sign images and verify them before deployment where the platform supports it.
9. Use a private registry with access control and image-retention policies.
10. At runtime, apply resource limits, read-only filesystem settings and restricted capabilities where appropriate.

The goal is to reduce the image's attack surface and ensure that the image deployed is the same approved image that was scanned.

### 20. What is Terraform State Drift?

**Answer:**

Terraform state drift happens when the real infrastructure no longer matches what Terraform records in its state file.

For example, Terraform state may say that an EC2 security group allows only a required application port, but someone manually changes the security group in the AWS console to allow an additional port. The real resource and the recorded state are now different.

Drift can happen because of manual console changes, changes made by another automation tool, or resource changes made outside Terraform.

### 21. How do you detect, prevent, and fix Terraform State Drift?

**Answer:**

**Detect:** run **terraform plan** so Terraform refreshes the observed resource information and compares it with the configuration and state. Review the proposed changes carefully. A scheduled plan can help identify drift early.

**Prevent:** make Terraform the approved path for infrastructure changes, restrict manual production changes, use code review, keep remote state and locking, and monitor cloud audit logs for out-of-band changes.

**Fix:** first decide whether the manual change was intended.

- If it was not intended, update the infrastructure back to the approved configuration through Terraform.
- If it was approved and should remain, update the Terraform configuration to represent the new desired state, then review and apply the plan.
- If the state itself is wrong or incomplete, use the appropriate import or state-recovery process carefully.

I would not blindly run **terraform apply** before understanding the plan because it could overwrite a legitimate change or make an unexpected infrastructure change.

### 22. How would you design DDoS Protection for a Public-facing API across Layer 3 (L3), Layer 4 (L4), and Layer 7 (L7)?

**Answer:**

I would design protection in layers. Using AWS as the example:

- **Layer 3 – Network:** use AWS Shield protections for supported public endpoints and work with the cloud provider's network-level DDoS protection. Keep origin resources private where possible.
- **Layer 4 – Transport:** use supported load-balancing and network protections, restrict exposed ports, use security groups and network ACLs carefully, and avoid exposing backend instances directly.
- **Layer 7 – Application:** put AWS WAF in front of the public banking API and use managed protections, rate-based rules and request filtering. Apply careful throttling to payment endpoints so abusive traffic is limited without blocking normal customer transactions. For APIs behind API Gateway, apply usage controls as appropriate.
- **Edge and origin protection:** use CloudFront where appropriate, cache eligible content and ensure clients cannot bypass the protected edge to reach the origin directly.
- **Resilience and response:** monitor request rates, error rates and latency, set alerts, prepare incident runbooks and test capacity and provider support procedures.

I would not rely on Auto Scaling alone to stop a DDoS attack. Scaling can help with legitimate demand, but edge filtering, rate controls and provider-level protection are needed to reduce malicious traffic.

This is an AWS-oriented reference design. The exact controls depend on the endpoint type, traffic profile, availability target and cloud services selected.

---

# ROUND 2 – TECHNICAL

> **Source note:** Exact interview questions were not recorded because the interview was attended using an office laptop. The areas below are retained as topics only. The preparation points are study notes, not reconstructed interviewer questions.

### 1. Kubernetes

Revise cluster architecture, control plane components, Pods, Deployments, ReplicaSets, Services, Ingress, ConfigMaps, Secrets, namespaces, RBAC, NetworkPolicy, probes, resource requests and limits, node scheduling, rolling updates and rollback. Be ready to explain how you would troubleshoot a Pending Pod, CrashLoopBackOff, ImagePullBackOff and service connectivity issue.

### 2. Deployments

Understand how a Deployment manages ReplicaSets and Pods. Revise rolling updates, rollout status, rollout history, rollback, readiness and liveness probes, maxSurge, maxUnavailable, replica counts and how to validate application health after a deployment.

### 3. Docker

Revise image versus container, Dockerfile instructions, image layers, multi-stage builds, volumes, networks, port mapping, container logs, exec, resource limits, non-root execution, image scanning and registry workflows. Be able to explain how you would troubleshoot a container that exits immediately.

### 4. Terraform

Revise providers, resources, data sources, variables, outputs, modules, state, remote backends, state locking, workspaces or environment separation, plan and apply, import, lifecycle rules, dependency graphs, drift and safe change review. Practise explaining how you would recover from a failed apply or state problem.

### 5. Jenkins

Revise controller and agent architecture, declarative pipeline syntax, stages, steps, credentials handling, parameters, shared libraries, plugins, build triggers, artifacts, parallel stages, approvals, agent labels and pipeline troubleshooting. Explain how you would secure Jenkins credentials and restrict agent permissions.

### 6. SBOM

A Software Bill of Materials is an inventory of components and dependencies included in a software artifact. Understand why teams generate it, the difference between direct and transitive dependencies, common formats such as SPDX and CycloneDX, how an SBOM supports vulnerability response, and why it should be associated with the exact artifact version. Do not claim a particular SBOM tool unless you have used it.

### 7. SAST

Revise static code analysis, supported languages, pull-request integration, severity, rule tuning, false positives, suppressions, quality gates and developer feedback. Know how SAST differs from DAST and SCA and why it should run early in the development process.

### 8. AWS Cloud

Revise VPC, public and private subnets, route tables, Internet Gateway, NAT Gateway, security groups, network ACLs, EC2, Auto Scaling, ALB, IAM roles and policies, S3, EBS, EKS, CloudWatch, KMS, Secrets Manager, WAF and high availability across Availability Zones. Use AWS as the primary cloud example because it is the most detailed platform in the current resume.

### 9. Networking

Revise TCP/IP, DNS, HTTP/HTTPS, TLS, routing, CIDR, subnetting, ports, NAT, load balancers, security groups, network ACLs, proxies, VPNs and common connectivity failure points. Be ready to explain how a request travels from a user to an application running behind a load balancer.

### 10. Trivy

Understand Trivy as a security scanner commonly used to scan container images, filesystems, repositories and infrastructure-as-code configurations. Revise where it fits in a pipeline, how to interpret vulnerabilities, severity thresholds, exit codes, false positives and how to rebuild images after patching. Trivy is not listed in the current resume as a confirmed hands-on tool, so describe it as conceptual knowledge unless that has changed.

### 11. Supply chain attack

Revise how attackers can compromise source code, dependencies, build systems, CI/CD runners, plugins, registries or software artifacts. Controls include protected source repositories, pinned and verified dependencies, isolated runners, least-privilege pipeline identities, secret protection, artifact signing, SBOM generation, image scanning, provenance and controlled deployment permissions.

### 12. Network Troubleshooting

Use a layered approach: confirm DNS resolution, test connectivity, validate routes and security rules, check the destination port and service listener, review load-balancer health checks, and inspect application logs. Know common tools such as **ip**, **ss**, **dig**, **nslookup**, **curl**, **ping**, **traceroute** and **tcpdump**. Explain what each result proves and what it does not prove.

### 13. Kubernetes Troubleshooting

Start with **kubectl get** and **kubectl describe** to understand resource status and events. Check Pod logs, previous container logs, node conditions, image pulls, resource requests and limits, probes, service selectors, EndpointSlices, DNS and NetworkPolicy. Trace the request path from Ingress or load balancer to Service and then to the Pod. Change one thing at a time and validate after each change.

---

## Final interview reminders

1. Keep your introduction consistent with V8: DevOps Engineer with 5+ years of experience, TCS, AWS Dev Operations Engineer in Cloud Infrastructure Operations.
2. AWS is your strongest documented cloud platform. Use AWS examples for architecture and IAM questions.
3. Do not claim hands-on implementation of SonarQube, Checkmarx, Semgrep, Trivy, Jaeger, OpenTelemetry or a formal SBOM platform unless you have actually used them.
4. For scenario questions, explain the sequence clearly: understand impact, contain risk, investigate with evidence, communicate, restore service, validate and prevent recurrence.
5. For shared Git history, prefer **git revert** to reverse a pushed commit. Avoid force-pushing rewritten history to shared branches.
6. For Terraform drift, inspect the plan before applying. Decide whether the real infrastructure or the Terraform configuration should change.
7. For Kubernetes and container security, cover identity, network controls, workload hardening, image trust, secrets, patching and monitoring.
8. Round 2 contains only recorded topic areas. Do not present the study notes as exact questions asked in that round.

---

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
