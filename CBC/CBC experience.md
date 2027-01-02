# CBC – Interview Experience

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

> **Preparation note:** All 25 interviewer questions are preserved verbatim from the supplied notes. Candidate-specific answers are aligned to **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**. The resume confirms AWS infrastructure operations, build/deployment workflows using Git, Maven, Jenkins and GitLab, Terraform, Docker, Kubernetes and monitoring. It does not specify a pipeline count, full pipeline architecture, hybrid-cloud project details, or named production automation scripts. Where the answer gives a recommended implementation pattern, it is labelled as such rather than presented as verified personal work.

## Candidate profile to use

- **Role:** AWS Dev Operations Engineer – Cloud Infrastructure Operations at Tata Consultancy Services (TCS).
- **Experience:** 5+ years in AWS infrastructure operations, enterprise Linux operations and production application delivery.
- **CI/CD:** Git, GitHub, GitHub Actions, Jenkins, GitLab CI/CD, AWS CodePipeline and Maven. The resume specifically describes build and deployment workflows using Git, Maven, Jenkins and GitLab for Java, Python and Node.js applications.
- **AWS:** EC2, VPC, IAM, S3, EBS, ELB/ALB, Auto Scaling, EKS, ECS, Lambda, Route 53, CloudWatch, AMIs, NAT and security groups.
- **Infrastructure / containers:** Terraform, CloudFormation, Ansible, Docker, Kubernetes (EKS, GKE, Minikube) and Helm.
- **Observability / security:** Prometheus, Grafana, CloudWatch, Nagios, Splunk, Kibana, IAM, least privilege, MFA, Secrets Manager, KMS, GuardDuty, WAF and Security Hub.
- **Automation / OS:** Python, Bash, cron, RHEL, SUSE, CentOS 7, Ubuntu, Solaris and HP-UX.
- **Certifications:** AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.
- **Important boundaries:** V8 does not state the number of Jenkins pipelines, whether every pipeline was built from scratch, named Python/Bash scripts, detailed hybrid architecture ownership or dedicated SAST/DAST/SCA scanner integrations. Do not invent those details.

---

# ROUND 1 – TECHNICAL

### 1. Can you introduce yourself?

**Answer:**

I’m a DevOps Engineer with 5+ years of experience in AWS infrastructure operations, enterprise Linux and production application delivery. I work at Tata Consultancy Services as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My experience includes AWS services such as EC2, VPC, IAM, S3, EBS, EKS, ECS, Lambda and CloudWatch, along with Terraform, CloudFormation, Jenkins, GitLab CI/CD, Docker and Kubernetes. I also use Python and Bash for operational automation and monitoring tools such as Prometheus, Grafana and Nagios. I hold RHCSA and Azure Fundamentals certifications, and I cleared the AWS Solutions Architect Associate exam. My current project is in the banking domain, where secure and reliable delivery is important for customer/account services and transaction workflows. I focus on controlled changes, protection of sensitive data, clear audit trails and service availability.

### 2. Can you walk me through a Jenkins CI/CD pipeline you built end-to-end for a product development?

**Answer:**

My resume confirms build and deployment workflows using Git, Maven, Jenkins and GitLab for Java, Python and Node.js applications. I would describe the exact pipeline I personally worked on and separate the stages I configured from the ones maintained by another team.

For a banking example, take a Java payment API. Its Jenkins pipeline would work like this:

1. A developer pushes code and raises a pull request in Git.
2. Jenkins is triggered by the approved repository event or webhook.
3. Jenkins checks out the source code.
4. Maven resolves dependencies and builds the payment API.
5. Unit tests and code-quality checks run.
6. The application package, such as a JAR, is created and stored in the approved artifact repository.
7. The pipeline deploys the same approved build to the test environment, then to production after the required approval.
8. Health checks validate the service, and a controlled test transaction checks the payment flow without using real customer funds.
9. The pipeline reports the result and stops or rolls back if the release fails its validation.

I would not claim that I designed every stage from scratch unless that is what I actually did. My resume confirms working with these build and deployment tools, but it does not name a particular product pipeline or its exact stages.

### 3. Can you explain the stages, triggers, and how you handle secrets in the pipeline?

**Answer:**

The main stages are source checkout, dependency installation, build, testing, quality and security checks, artifact publishing, deployment and post-deployment validation.

A pipeline can be triggered by a pull request, a push to a branch, a merge to the main branch, a tag or a manual release approval. Production deployment should normally have stronger approval and access controls than a development build.

For a banking service, I do not put database passwords, payment gateway tokens or AWS access keys in the Jenkinsfile or Git repository. I would use Jenkins Credentials or an approved external secrets manager, restrict credential access to the required job, mask values in logs and rotate them. For AWS deployment, I prefer short-lived role-based credentials over long-lived access keys. The deployment role should have only the permissions needed for that environment.

### 4. Why Jenkins and why not GitHub Actions?

**Answer:**

Jenkins is a flexible automation server. It is useful when an organisation needs custom pipeline logic, self-managed agents, a large plugin ecosystem or integration with existing internal systems.

GitHub Actions is tightly integrated with GitHub repositories and pull requests. It is often simpler when the source code and engineering workflow already live in GitHub.

I would not say Jenkins is always better. I would choose based on the current source-control platform, required integrations, runner model, governance, maintenance effort and team skills. My resume lists both Jenkins and GitHub Actions, as well as GitLab CI/CD.

### 5. When would you choose Jenkins, and when would you choose GitHub Actions?

**Answer:**

I would choose **Jenkins** when the organisation needs a highly customised, self-managed CI/CD platform, existing Jenkins shared libraries or integrations, or control over its own agents and network.

I would choose **GitHub Actions** when the code is already hosted in GitHub and the team wants workflow automation close to pull requests, commits and releases, with less Jenkins-server maintenance.

I would compare security, secrets, runner isolation, scale, reliability, cost and maintainability before deciding. Both can build, test and deploy applications securely when configured correctly.

### 6. Suppose a Kubernetes Pod is stuck in CrashLoopBackOff. How would you debug it in production?

**Answer:**

I would troubleshoot in this order:

1. Check the Pod status and restart count using **kubectl get pods**.
2. Describe the Pod and read its events using **kubectl describe pod**.
3. Check the current container logs using **kubectl logs**.
4. If it restarted, check the previous container logs using **kubectl logs --previous**.
5. Check whether the command, environment variables, ConfigMaps, Secrets and mounted volumes are correct.
6. Check liveness and startup probes. A badly configured probe can repeatedly restart a healthy application.
7. Check memory or CPU limits and look for OOMKilled.
8. Check whether the payment service can reach its database, message queue and approved downstream banking service.
9. After identifying the cause, make one controlled fix and verify the Pod becomes Ready.

I would avoid deleting Pods repeatedly without understanding the reason because the same failure may immediately return.

### 7. How would you configure RBAC so that developers can deploy only to their own namespaces?

**Answer:**

I would create a separate namespace for each team or application and use a namespace-scoped Role and RoleBinding.

The Role would grant only the required deployment permissions, such as managing Deployments, Pods and Services in that namespace. The RoleBinding would bind that Role to the relevant developer group or service account. I would avoid granting cluster-admin or broad ClusterRole permissions.

I would also restrict access to Secrets, service accounts and production namespaces separately. Access should be tested using the developer identity to confirm that deployment works in the allowed namespace but is denied in other namespaces.

### 8. How do you manage Terraform state across multiple environments when multiple team members are working?

**Answer:**

I would use a remote backend rather than keeping state on an individual's laptop. For AWS, an S3 backend can provide central storage, encryption, versioning and restricted IAM access. I would enable the locking mechanism supported by the Terraform version and backend configuration so two people do not apply changes to the same state at the same time.

I would keep separate state for each independent environment, such as development, staging and production. Access to production state should be more restricted. Changes should go through pull requests and a reviewed Terraform plan.

### 9. Should the Terraform state file be maintained per team, per environment, or per resource?

**Answer:**

I would normally organise state around an independently managed infrastructure boundary, which is often per environment and per stack or component, rather than creating one state file per individual resource.

For example, a team's development VPC and its production VPC should normally have separate state because they have different access, change and failure boundaries. A large platform may also split state by components such as networking, EKS and application infrastructure.

The correct boundary depends on ownership, blast radius, permissions, deployment frequency and dependencies. The goal is to keep state manageable while avoiding unnecessary coupling.

### 10. What do you mean by per environment versus per resource?

**Answer:**

**Per environment** means maintaining separate state for development, staging and production. A change in development does not directly affect the production state.

**Per resource** would mean splitting every individual resource into a separate state file, such as one state for one security group and another for one EC2 instance. That usually creates too much state and dependency management overhead.

A practical design is separate state per environment and per logical infrastructure stack, such as networking or application platform, rather than one state file for every small resource.

### 11. Can you explain the different security tools you have integrated into your CI/CD pipeline?

**Answer:**

My V8 resume confirms build and deployment workflows using Git, Maven, Jenkins and GitLab, and lists AWS security services such as IAM, Secrets Manager, KMS, GuardDuty, WAF and Security Hub. It does not name dedicated SAST, DAST, SCA or container-scanning products as tools I integrated into a pipeline.

In a secure pipeline design, I would include:

- Secret scanning before code is merged.
- SAST for source-code vulnerabilities.
- SCA for vulnerable third-party dependencies.
- Container image scanning before publishing an image.
- IaC scanning for Terraform and deployment manifests.
- Artifact integrity and controlled release approvals.

I would name only the scanners I personally configured. The important point is to connect each scan to a clear policy, owner and remediation path.

### 12. If a SAST scan reports 200 findings in a release, would you block the pipeline? Why or why not?

**Answer:**

I would not block or allow the release based only on the number 200. For a banking API, I would review severity, exploitability, whether customer or transaction data is at risk, false positives, whether findings are new, and the release policy.

If there are confirmed critical or high-risk vulnerabilities that violate the release policy, I would block promotion until they are fixed or formally risk-accepted. If many findings are low-risk or duplicates, they can be prioritised and assigned without treating all 200 as equally urgent.

I would never suppress findings just to make the pipeline green. Any exception should have an owner, reason, approval and expiry date.

### 13. Who decides whether vulnerabilities can be skipped or whether the pipeline should be blocked?

**Answer:**

The decision should be governed by the organisation's security policy and risk-acceptance process, not by one DevOps engineer making an informal decision.

Security or application-security teams define severity thresholds and required controls. The application owner and authorised risk owner assess the business impact. Compliance stakeholders may also be involved for regulated systems. DevOps implements the pipeline gates and makes sure the approved decision is enforced.

A developer should not be able to bypass a critical gate simply because a release is urgent.

### 14. Are those security decisions taken by you, or are they backed by management/security policies?

**Answer:**

I would follow the approved security and release policy. My responsibility is to provide technical evidence, identify the impact, raise the finding and implement the pipeline control.

I should not independently waive a mandatory security requirement. If an exception is justified, it should go through the documented approval process with a named risk owner and expiry date. That keeps the decision auditable and consistent.

### 15. Suppose a developer accidentally commits an AWS Access Key to a Git repository. What would you do?

**Answer:**

I would treat it as a credential exposure and act immediately. If the key can access a production banking workload, I would use the incident process and invalidate it immediately:

1. Identify the exposed IAM access key and the affected AWS account and user.
2. Disable or deactivate the exposed key immediately, or revoke it through the approved IAM incident process.
3. Check CloudTrail and relevant security alerts for suspicious use of the key.
4. Create a replacement credential only if the workload still needs one, preferably moving to an IAM role or short-lived credentials.
5. Update the application or pipeline securely and validate that it works.
6. Remove the secret from the repository and history as a secondary clean-up step.
7. Notify the security team, record the incident and investigate how the key was committed.

The most important first step is to invalidate the exposed credential. Removing it from the latest source file does not make the leaked key safe again.

### 16. When such a secret is committed, do you only report it, or do you perform the remediation yourself?

**Answer:**

I would follow the incident ownership process. If I am authorised and responsible for the affected AWS account or pipeline, I would help disable the exposed key, arrange a safe replacement and validate the workload. If the account or credential is owned by another team, I would immediately alert that owner and coordinate the remediation.

I would not wait for a routine ticket response while an active credential remains exposed. I would also keep the security or incident team informed and record the actions.

### 17. If you had to remove the leaked secret yourself, do you know how to remove it properly so that it cannot be retrieved later?

**Answer:**

I would do two separate things: revoke the credential and then clean the repository history.

First, I would disable the key. That is what prevents the exposed credential from being used against AWS. Then I would remove it from the current code and rewrite Git history using a tool such as **git-filter-repo**, following the repository owner's incident procedure.

After history rewriting, I would coordinate a controlled force-push, ask contributors to re-clone or carefully reset their copies, and check branches and tags. I would also consider forks, pull-request references, CI logs, caches and other copies.

I cannot guarantee the string is erased from every clone, fork or external cache. That is why revocation and rotation are essential; Git history cleanup is not a substitute.

### 18. Specifically, if it is an AWS Access Key, what should be your first action?

**Answer:**

My first action is to **deactivate the exposed access key in IAM** so it can no longer be used. I would then investigate CloudTrail for possible use, notify the security team and arrange safe replacement credentials if the application still requires access.

I would not spend the first few minutes rewriting Git history while the key remains active.

### 19. Deleting and recommitting is not enough because the key still exists in Git history. What else would you do to ensure it is completely secured?

**Answer:**

I would follow this order:

1. Deactivate the leaked access key and check for unauthorised use.
2. Remove the secret from the current source code and move to a safer identity method.
3. Use **git-filter-repo** to remove the secret from repository history.
4. Coordinate the rewritten history with repository administrators and contributors, including a controlled force-push.
5. Review branches, tags, pull requests, forks, build logs, caches and cloned repositories.
6. Run secret scanning again to check for remaining copies.
7. Keep the old key revoked permanently and monitor for suspicious activity.

Even after history rewriting, copies may remain outside the central repository. The credential must be considered compromised and never reactivated.

### 20. Can you explain your experience working with a hybrid architecture?

**Answer:**

My V8 resume does not describe a specific hybrid-cloud architecture or provide detailed on-premises-to-cloud project responsibilities, so I would not claim ownership of one.

At a design level, a hybrid architecture connects on-premises systems with cloud resources. For AWS, this could use Site-to-Site VPN or Direct Connect, private VPC subnets, controlled routing, DNS integration, identity federation and centralised logging. Security groups and firewalls should allow only required communication.

I would explain the business reason, connectivity, routing, security boundaries and failure handling for a real environment only if I had personally worked on those details.

### 21. Prometheus has alerted on high memory usage on a node. How would you triage and investigate the issue?

**Answer:**

First, I would identify the affected node, the alert duration and whether workloads on that node are impacted. Then I would:

1. Check memory utilisation, available memory, swap and memory pressure, and whether the payment API is affected.
2. Compare the current graph with the normal baseline and recent deployments or traffic changes.
3. Use commands such as **free -h**, **top** or **ps** to identify processes consuming memory on a Linux node.
4. In Kubernetes, check node and Pod usage using **kubectl top nodes** and **kubectl top pods --all-namespaces**.
5. Check for OOMKilled containers, restart counts and memory limits.
6. Review application logs and recent changes to identify a leak or abnormal workload.
7. Check whether traffic or scheduled jobs increased suddenly.
8. Mitigate safely by scaling, moving workloads or restarting only when the evidence and runbook support it.

After recovery, I would validate memory returns to normal and track the root cause.

### 22. What if the high memory usage is caused by a sudden traffic spike or an attack?

**Answer:**

I would first establish whether the traffic is legitimate or suspicious by checking request rate, source distribution, endpoint patterns, error rates and application logs.

If it is legitimate demand, I would scale the application through the approved Auto Scaling or Kubernetes scaling mechanism and check database and downstream capacity too.

If it looks malicious, I would involve the security team, apply approved WAF or rate-limiting rules, block clearly malicious sources where appropriate and protect the origin. I would monitor the impact and avoid blocking legitimate users without evidence.

I would not rely only on adding more nodes. Scaling helps capacity, but attack traffic also needs filtering and response controls.

### 23. Can you give an example of a Python or Bash script that you wrote to automate a real operational task (not CI/CD related)?

**Answer:**

My resume lists Python and Bash for operational automation, but it does not identify a specific script. I should use a real script I personally wrote rather than invent an example and present it as production work.

A simple operational example I can explain, if it matches my actual work, is a disk-usage check for a banking application server. It reads filesystem usage, compares it with a threshold and alerts the operations team before logs or transaction-processing services run out of space. The script should report the host, mount point, current usage and timestamp so the operations team can investigate.

I would explain the actual trigger, output, error handling and how the team used the result. I would only quote a time saving if I had measured it.

### 24. What other automation work have you done? What else would you like to add that demonstrates your scripting experience?

**Answer:**

My resume supports Python and Bash automation in an infrastructure-operations context. I would give two or three genuine examples from my own work, such as recurring health checks, log analysis, filesystem monitoring or collecting operational data, but I would not claim a specific script unless I had written it.

To strengthen this area, I would also build reusable scripts with input validation, clear exit codes, logging, error handling and safe retry behaviour. I would keep credentials outside the script and use approved identities. That makes automation safe to operate, not just quick to write.

### 25. Do you have any questions for me?

**Answer:**

Yes, thank you. I would like to understand how the engineering team manages CI/CD and production operations today. Which parts of the platform would this role own directly, and what are the main reliability or security improvements you expect the selected engineer to deliver in the first three months?

---

## Final interview reminders

1. Your resume confirms Jenkins and GitLab build/deployment workflows, but does not state that you built every pipeline from scratch. Be precise about what you configured, maintained or supported.
2. For security findings, assess severity and business risk; do not block or allow a release based only on the number of findings.
3. For a leaked AWS access key, deactivate it first. Git history cleanup comes after credential revocation.
4. For Terraform, use remote state, locking and separate state boundaries for independently managed environments or stacks.
5. For Kubernetes CrashLoopBackOff and node-memory alerts, use events, logs, resource metrics and recent changes before taking action.
6. Do not invent a hybrid-cloud project or a named operational script. Use an actual example from your experience.
7. V8 confirms a 40% MTTR reduction through monitoring and observability improvements. Do not misstate that as a deployment-time reduction.

---

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
