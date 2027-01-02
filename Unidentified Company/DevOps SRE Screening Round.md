# Interview Questions : Unidentified Company – DevOps SRE Screening Round

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

## Questions

1. How would you differentiate traditional DevOps from Site Reliability Engineering?
2. What is an error budget, and how do you use it in release decisions?
3. How do you measure the effectiveness of an SRE practice?
4. How would you automate a repetitive operational task in Python?
5. How do you manage secrets or credentials securely in automation scripts?
6. How does Terraform ensure idempotency in resource creation?
7. How do you manage multiple environments such as development, staging and production in Terraform?
8. What is the difference between metrics, logs and traces?
9. How do you prioritise incidents during a major outage?
10. How do you implement rollback mechanisms in CI/CD pipelines?
11. How do you ensure high availability in AWS ECS deployments?
12. How do you define and measure SLIs and SLOs?
13. How do you troubleshoot a Linux server with high CPU load?
14. How do you implement secrets management in CI/CD?
15. How do you enforce compliance as code?

---

## Interview Questions Category wise

### 1. SRE Principles and Reliability
- How would you differentiate traditional DevOps from Site Reliability Engineering?
- What is an error budget, and how do you use it in release decisions?
- How do you measure the effectiveness of an SRE practice?
- How do you prioritise incidents during a major outage?
- How do you define and measure SLIs and SLOs?

### 2. Automation, Terraform and Secure Delivery
- How would you automate a repetitive operational task in Python?
- How do you manage secrets or credentials securely in automation scripts?
- How does Terraform ensure idempotency in resource creation?
- How do you manage multiple environments such as development, staging and production in Terraform?
- How do you implement rollback mechanisms in CI/CD pipelines?
- How do you implement secrets management in CI/CD?
- How do you enforce compliance as code?

### 3. Observability, Linux and Availability
- What is the difference between metrics, logs and traces?
- How do you ensure high availability in AWS ECS deployments?
- How do you troubleshoot a Linux server with high CPU load?

---

# Answers

## 1. How would you differentiate traditional DevOps from Site Reliability Engineering?

**Suggested answer:**

"DevOps is a culture and set of practices that bring Development and Operations together to deliver software faster and more reliably through automation, collaboration and continuous feedback.

SRE applies software engineering principles to operations, with a stronger focus on measurable reliability. It uses concepts such as SLIs, SLOs, error budgets, automation and incident learning to balance reliability with feature delivery.

So I would say DevOps describes the broader culture and delivery approach, while SRE gives us a structured engineering model to operate services against reliability objectives."

| DevOps | SRE |
|---|---|
| Culture and shared ownership | Engineering discipline for service reliability |
| CI/CD, automation and collaboration | SLIs, SLOs, error budgets and toil reduction |
| Focus on the delivery lifecycle | Focus on service health and reliability outcomes |
| Developers and operations share responsibilities | SRE applies engineering practices to operational problems |

## 2. What is an error budget, and how do you use it in release decisions?

**Suggested answer:**

"An error budget is the amount of unreliability a service can have while still meeting its SLO. For example, if the availability SLO is 99.9% over a 30-day period, the allowed unavailability is approximately 43.2 minutes.

If the service is within its error budget, we can continue normal releases while monitoring risk. If the budget is being consumed too quickly or exhausted, we slow down or pause risky releases and focus on reliability work such as fixing recurring failures, improving capacity or strengthening rollback."

**Calculation:**

`Error budget = 1 - SLO`

For a 99.9% availability objective:

`0.1% × 30 days = 43.2 minutes`

The actual policy should define whether the budget is measured over a rolling window, how fast it is burning and which changes require a release freeze.

## 3. How do you measure the effectiveness of an SRE practice?

**Suggested answer:**

"I measure it through reliability and operational outcomes, not simply by counting automation scripts. I look at whether the service is meeting its SLO, whether incidents are becoming less frequent or shorter, and whether engineers are spending less time on repetitive manual work.

Useful measures include availability, latency, error rate, throughput, SLO attainment, error-budget burn, MTTD, MTTR, change-failure rate, deployment frequency, toil hours and repeat-incident rate. I compare the baseline before the improvement with the results after it."

**Example:** If an alert improvement reduces time to detect an outage, I should see lower MTTD. If runbook automation reduces restoration time, I should see a measurable MTTR improvement.

## 4. How would you automate a repetitive operational task in Python?

**Suggested answer:**

"First, I identify a task that is repetitive, rule-based and safe to automate. I define the inputs, expected output, permissions, failure scenarios and audit requirements. Then I write a small Python script, add input validation, structured logging, exception handling and a dry-run option where an action changes production.

For example, a script could check whether a list of EC2 instances is running and report instances that do not match the expected state. I would test it against non-production resources first, then schedule it or integrate it into an approved pipeline."

**Simple example – read and report instance IDs with Boto3:**

~~~python
import boto3  # Import the AWS SDK for Python.

ec2 = boto3.client("ec2", region_name="ap-south-1")  # Connect to EC2 in this region.
response = ec2.describe_instances()  # Get information about EC2 instances.

for reservation in response["Reservations"]:  # Go through each group of instances.
    for instance in reservation["Instances"]:  # Go through each instance.
        print(instance["InstanceId"])  # Print the instance ID.
~~~

For production use, I would add pagination, error handling, structured logs, account/region validation and least-privilege IAM permissions. This is an example design, not a claim that this exact script is in the resume.

## 5. How do you manage secrets or credentials securely in automation scripts?

**Suggested answer:**

"I do not hard-code secrets in the script or commit them to Git. I prefer workload identity or an instance/task role so the script can receive temporary credentials without storing long-lived access keys.

For application secrets, I use a managed secret store such as AWS Secrets Manager or Parameter Store. The script retrieves only the secret it needs at runtime using a restricted IAM role. I also avoid printing secrets in logs, rotate credentials, use encrypted storage and monitor access."

**Good practices:**
- Prefer IAM roles, OIDC or other short-lived identity over static access keys.
- Store application secrets in Secrets Manager or an approved vault.
- Restrict access to the exact secret and actions required.
- Mask sensitive pipeline output and never echo credentials.
- Rotate secrets and audit retrieval.
- Keep secrets out of command-line arguments where they can appear in process listings.

## 6. How does Terraform ensure idempotency in resource creation?

**Suggested answer:**

"Terraform uses configuration and its state file to understand the resources it manages. When I run `terraform plan`, it compares the desired configuration with the recorded state and the real infrastructure by refreshing resource information through the provider.

If the infrastructure already matches the configuration, Terraform should propose no change. If something is missing or drifted, it calculates the required change. The apply operation then moves the infrastructure toward the desired state.

This is how repeated runs can be idempotent, assuming stable configuration, correct state and provider behaviour. It is not a guarantee that every external action or provisioner is idempotent."

**Commands:**

~~~bash
terraform init  # Run the Terraform command.
terraform plan  # Run the Terraform command.
terraform apply  # Run the Terraform command.
terraform plan  # Run the Terraform command.
~~~

After a successful apply, the second plan should ideally show no changes if nothing has changed externally.

## 7. How do you manage multiple environments such as development, staging and production in Terraform?

**Suggested answer:**

"I keep reusable infrastructure definitions in Terraform modules and separate environment-specific configuration such as instance sizes, CIDRs and replica counts in different variable files.

For stronger environment isolation, I prefer separate state files and separate access boundaries for development, staging and production. Those environments can use separate backend keys or separate backend configurations. Terraform workspaces are another option when environments share the same configuration and lifecycle, but I would not rely on workspaces alone when production needs different credentials or stronger isolation."

**Example structure:**

~~~text
infra/
  modules/
    vpc/
    app/
    database/
  environments/
    dev/
      main.tf
      backend.hcl
      terraform.tfvars
    stage/
      main.tf
      backend.hcl
      terraform.tfvars
    prod/
      main.tf
      backend.hcl
      terraform.tfvars
~~~

Use separate cloud accounts or projects for stronger isolation, restrict who can apply production changes, protect the state backend, and use reviewed plan/apply workflows.

## 8. What is the difference between metrics, logs and traces?

**Suggested answer:**

"Metrics are numerical measurements over time, such as CPU utilization, request rate, latency and error percentage. They tell me that something is changing and help identify trends.

Logs are timestamped records of individual events. They help explain what happened, such as an application exception or failed database connection.

Traces follow a single request across multiple services. They show where time was spent and which downstream service caused delay or failure.

Together, metrics alert me to a problem, logs give event details, and traces help identify the component responsible for a slow or failed request."

| Signal | Main question it answers | Example |
|---|---|---|
| Metrics | What is happening over time? | CPU at 90%, HTTP 5xx rate rising |
| Logs | What happened in this component? | Authentication exception with request ID |
| Traces | Where did this request spend time? | API → payment service → database |

## 9. How do you prioritise incidents during a major outage?

**Suggested answer:**

"First, I assess customer impact and scope. I prioritise incidents that affect critical business journeys, many users, data integrity or security. I establish an incident lead, technical responders and a communication channel, and make sure the team has one shared view of facts.

I stabilise the service first, which may mean rollback, traffic shifting, disabling a faulty feature or scaling capacity. In parallel, I communicate updates to stakeholders, track actions and record a timeline. Once the service is restored, we complete root-cause analysis and follow-up actions."

**Priority factors:**
1. Customer impact, number of users and criticality of the service.
2. Security, data loss or integrity risk.
3. Scope: one component, one region or the full platform.
4. Availability of a safe mitigation or rollback.
5. Business deadlines and dependencies.

## 10. How do you implement rollback mechanisms in CI/CD pipelines?

**Suggested answer:**

"I make each release traceable and deploy an immutable artifact, such as a versioned package or container image digest. Before deployment, I retain the last known good version and validate the release using health checks and smoke tests.

If the deployment fails, the pipeline can stop promotion and roll back to the previous version. For Kubernetes, I can use a rollout undo for a Deployment if the previous ReplicaSet is still available. For blue-green deployment, I can switch traffic back to the old environment. For database changes, I prefer backward-compatible migrations because rolling back the application alone may not reverse a destructive schema change."

Useful Kubernetes commands:

~~~bash
kubectl rollout status deployment/my-app -n production  # Check the rollout.
kubectl rollout history deployment/my-app -n production  # Check the rollout.
kubectl rollout undo deployment/my-app -n production  # Check the rollout.
~~~

A mature rollback design also covers configuration compatibility, database migrations, feature flags, artifact retention and post-rollback validation.

## 11. How do you ensure high availability in AWS ECS deployments?

**Suggested answer:**

"I run the ECS service across multiple Availability Zones and use a load balancer with health checks. I define a desired task count that leaves capacity if one task or Availability Zone becomes unhealthy, and I use deployment health checks and deployment circuit-breaker rollback where appropriate.

I also define task CPU and memory correctly, configure service auto scaling, keep tasks stateless where possible, store persistent data outside the task, and monitor ECS service events, task failures and target health."

**Practical design:**
- ECS service spread across at least two Availability Zones.
- ALB target group with health checks for HTTP services.
- Multiple desired tasks, subject to load and availability targets.
- Private subnets for tasks and controlled outbound access.
- Auto Scaling using CPU, memory or request-count metrics.
- Deployment minimum/maximum healthy percentages and rollback/circuit-breaker configuration.
- External state in RDS, S3, ElastiCache or other managed services as appropriate.
- CloudWatch alarms, logs and ECS service event monitoring.

## 12. How do you define and measure SLIs and SLOs?

**Suggested answer:**

"An SLI is the measurement of a service characteristic, such as successful request ratio or latency. An SLO is the target value we want to achieve for that SLI over a defined time window. An SLA is an external commitment, often with contractual consequences.

For an API, I might define availability as successful eligible requests divided by total eligible requests, and a latency SLI such as the percentage of requests completed under a defined threshold. I would choose the SLO based on user expectations and actual service requirements, then track it using metrics and error-budget burn alerts."

**Example:**
- SLI: percentage of valid requests returning a successful response.
- SLO: 99.9% over a rolling 30-day period.
- Error budget: 0.1% of eligible requests may fail during that window.

Avoid choosing a 99.99% SLO only because it sounds impressive. It should be realistic and aligned to customer impact and architecture.

## 13. How do you troubleshoot a Linux server with high CPU load?

**Suggested answer:**

"First, I confirm whether the system has high load average, high CPU utilisation or processes waiting on I/O, because these are not identical. I use `top` or `htop` to find the process consuming CPU, then use `ps` to inspect it.

I check whether the process is expected, whether there was a recent deployment or traffic spike, and whether the system is spending time in user, system, I/O wait or steal. I check logs and resource pressure before restarting anything. If it is an application process, I coordinate with the application owner and use a controlled mitigation."

**Commands:**

~~~bash
uptime # Check system load averages.
top # View CPU and process activity.
ps -eo pid,ppid,cmd,%cpu,%mem --sort=-%cpu | head # Show top CPU processes.
vmstat 1 5 # Sample memory and CPU activity five times.
mpstat -P ALL 1 5 # Check usage for each CPU.
iostat -xz 1 5 # Check disk I/O performance.
free -h # Check RAM and swap.
journalctl -p warning --since "30 minutes ago" # Read recent warnings.
~~~

High load with low CPU can indicate blocked tasks or I/O wait. On virtual machines, high steal time can indicate host CPU contention.

## 14. How do you implement secrets management in CI/CD?

**Suggested answer:**

"I keep secrets outside the repository and avoid placing them directly in YAML files. In a GitHub Actions or GitLab pipeline, I use the platform's protected secret store or, preferably for AWS, OIDC federation to obtain short-lived credentials.

For application credentials, the pipeline can retrieve values from AWS Secrets Manager using a narrowly scoped role. I restrict which branches and environments can access secrets, use approvals for production, mask output, rotate secrets and audit access. The application should also retrieve its runtime secrets securely rather than receiving every secret during the build."

**Good practice:** Build artifacts should not contain credentials. Use environment protection, least privilege and short-lived tokens.

## 15. How do you enforce compliance as code?

**Suggested answer:**

"I translate compliance requirements into automated checks that can run during infrastructure planning, image building and deployment. For Terraform, I can use policy-as-code tools such as HashiCorp Sentinel or Open Policy Agent-based checks to reject non-compliant infrastructure plans.

For example, a policy can require encryption, approved regions, mandatory tags, private networking or restricted public access. I also use cloud-native controls such as AWS Config rules and organization policies to detect or prevent drift after deployment.

I keep evidence of policy results, exceptions and approvals so compliance is auditable."

**Typical controls:**
- Terraform plan policy checks.
- IaC scanning for insecure configuration.
- Image and dependency vulnerability scanning.
- Cloud-native configuration rules and organisation guardrails.
- IAM least privilege and secret handling controls.
- Logging, retention, alerting and evidence collection.
- Controlled exceptions with owner, reason and expiry.

---

# Resume Alignment and Accuracy Notes

The candidate profile is aligned exclusively to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**: **DevOps Engineer** with 5+ years of experience; TCS (April 2021–Present) as an AWS Dev Operations Engineer in Cloud Infrastructure Operations; Pune, India; serving notice period with one month remaining; B.E. Mechanical Engineering, University of Mumbai, 2019; AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals. The resume supports AWS infrastructure operations, Terraform, CloudFormation, Ansible, Jenkins, GitLab CI/CD, Git/GitHub/GitHub Actions, Docker, Kubernetes (EKS, GKE, Minikube), Helm, monitoring, Python and Bash. V8 also documents ServiceNow platform development, AWS security patching and passwordless authentication using managed identities. Linux administration is a supporting skill, not the candidate’s primary job title. GCP is listed in the skills section, but the resume does not state GCP-only years or give detailed GCP project responsibilities. The resume does not name a client or a specific project. Do not claim tools, implementation details, project metrics or ownership that the resume does not support. Preserve each interviewer question exactly as provided.
# Technical References

1. Google SRE book – Error budgets: https://sre.google/workbook/error-budget-policy/
2. Google SRE book – SLOs: https://sre.google/workbook/implementing-slos/
3. Terraform – State: https://developer.hashicorp.com/terraform/language/state
4. Terraform – Workspaces: https://developer.hashicorp.com/terraform/language/state/workspaces
5. AWS ECS – Deployment circuit breaker: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html
6. AWS ECS – Service auto scaling: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html
7. Prometheus – Alerting rules: https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/
8. AWS – IAM roles for workloads and secrets: https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html
9. Open Policy Agent: https://www.openpolicyagent.org/docs/latest/

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
