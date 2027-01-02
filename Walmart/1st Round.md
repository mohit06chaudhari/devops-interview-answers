# Interview Questions : Walmart – 1st Round

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

## Questions

1. Can you start with your introduction?
2. What is your notice period?
3. What is your last working day?
4. Is there a way to negotiate the 60-plus-day notice period?
5. What is an incident, and how do you approach an incident or a major incident?
6. Do you have knowledge of scripting?
7. How would you write a script to find files older than seven days and delete them?
8. Why are you switching jobs?
9. Are you currently in Bangalore or Whitefield?
10. Are you working from home or from the office?
11. Do you have the AWS Certified Solutions Architect certification?
12. If an offer is provided, how soon can you join? Is it three months or two months?
13. Have you submitted your resignation papers and are you currently searching for a job?
14. Have you worked with Kubernetes?
15. What is a Kubelet?
16. What is a Pod and what is a container? What is the difference between them?
17. Do you know what a Readiness Probe is? What does it do?
18. Assume an application is down and the team wants to move it from one data centre to another in an active-active setup. What checks would you perform?
19. Before initiating failover, what pre-checks would you perform in the other data centre?
20. If traffic moves from data centre A to data centre B, would you check the exact size and capacity of the load, given that all traffic will shift?
21. What would you do if you needed to increase the load or capacity in the other data centre?
22. How many dashboards are you monitoring? Are you watching them continuously, or do alerts come to you for investigation?

## Interview Questions Category wise

### 1. Introduction / Profile / HR
1. Can you start with your introduction?
2. What is your notice period?
3. What is your last working day?
4. Is there a way to negotiate the 60-plus-day notice period?
8. Why are you switching jobs?
9. Are you currently in Bangalore or Whitefield?
10. Are you working from home or from the office?
11. Do you have the AWS Certified Solutions Architect certification?
12. If an offer is provided, how soon can you join? Is it three months or two months?
13. Have you submitted your resignation papers and are you currently searching for a job?

### 2. Incident Management / Scripting
5. What is an incident, and how do you approach an incident or a major incident?
6. Do you have knowledge of scripting?
7. How would you write a script to find files older than seven days and delete them?

### 3. Kubernetes Fundamentals
14. Have you worked with Kubernetes?
15. What is a Kubelet?
16. What is a Pod and what is a container? What is the difference between them?
17. Do you know what a Readiness Probe is? What does it do?

### 4. High Availability / Data Centre Failover / Capacity
18. Assume an application is down and the team wants to move it from one data centre to another in an active-active setup. What checks would you perform?
19. Before initiating failover, what pre-checks would you perform in the other data centre?
20. If traffic moves from data centre A to data centre B, would you check the exact size and capacity of the load, given that all traffic will shift?
21. What would you do if you needed to increase the load or capacity in the other data centre?

### 5. Monitoring / Observability
22. How many dashboards are you monitoring? Are you watching them continuously, or do alerts come to you for investigation?

# 🎯 Summary Insight

This round covered both HR screening and practical operations. The interviewer checked the candidate's availability and joining timeline, then moved into incident handling, Bash/Python scripting, Kubernetes basics, active-active failover, capacity planning and monitoring. For the data-centre questions, the important point is to show a safe sequence: understand impact, verify the recovery site and data, confirm it can handle the full peak load, shift traffic in a controlled way, and validate application and transaction health. Do not quote an exact notice date, dashboard count, traffic figure, RTO or RPO unless it has been confirmed.

# Answers

# 1. Can you start with your introduction?

### Answer

I'm a DevOps Engineer with 5+ years of experience in AWS infrastructure management, enterprise Linux operations and production application delivery. I have been with Tata Consultancy Services (TCS) since April 2021 as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My work includes AWS infrastructure provisioning and operations using EC2, VPC, IAM, S3, EBS, EKS, ECS, Lambda, Route 53, Auto Scaling, load balancing and CloudWatch. I work with Terraform and CloudFormation for infrastructure provisioning; Git, Maven, Jenkins and GitLab CI/CD for build and deployment workflows; Docker, Kubernetes and Helm for application delivery; and CloudWatch, Prometheus, Grafana and Nagios for monitoring. I also use Python and Bash for operational automation and support production incidents, changes and releases with Development and QA teams. I hold RHCSA and Microsoft Azure Fundamentals certifications, and I cleared the AWS Certified Solutions Architect – Associate (SAA-C03) exam on 21 November 2026.

# 2. What is your notice period?

### Answer

I am currently serving my notice period. My latest resume states that approximately one month remains. I can confirm the exact last working day from the formal HR communication.

# 3. What is your last working day?

### Answer

My confirmed last working day is **[DD Month YYYY]**, as per the date communicated by HR. I can share the formal confirmation from my employer if required.

*Before the interview, replace the bracketed date with the exact date shown in your resignation or HR system. Do not estimate it.*


# 4. Is there a way to negotiate the 60-plus-day notice period?

### Answer

I can discuss an early release with my manager and HR. I would first make sure that my knowledge transfer, documentation and pending responsibilities are completed properly. If the team agrees, I can request an earlier relieving date. I would not promise an early release until it is formally approved. At present, I have approximately one month remaining in my notice period.


# 5. What is an incident, and how do you approach an incident or a major incident?

### Answer

An incident is an unplanned interruption or degradation of a service. A major incident is one with high business or customer impact, such as a critical application being unavailable, multiple services being affected or an important business function failing.

My approach is:

1. **Acknowledge and assess:** Check the alert, severity, affected service and business impact.
2. **Triage:** Identify which users or transactions are affected and whether the issue is limited to one service or is broader.
3. **Investigate:** Check recent deployments or changes, application logs, metrics, Kubernetes events, infrastructure health and dependent services.
4. **Coordinate:** In a major incident, involve the incident lead and the relevant application, database, network or security teams. Keep updates clear and regular.
5. **Restore safely:** Apply the approved mitigation, such as rollback, scaling or traffic redirection, depending on the confirmed cause.
6. **Validate:** Confirm that the application is healthy and that the actual business flow is working. For business-critical transactions, I would also verify pending or uncertain transaction states rather than assuming that an HTTP error means the transaction failed.
7. **Close the loop:** Record the timeline, root cause, resolution and preventive actions in the incident record or post-incident review.

The priority during a major incident is to reduce customer impact and restore service safely. Root-cause analysis and permanent corrective actions follow once the service is stable.


# 6. Do you have knowledge of scripting?

### Answer

Yes. I have working knowledge of Bash and Python. I use scripting for routine Linux and operational tasks, such as checking system health, searching logs, file and directory operations, and automating repetitive activities. I also use cron to schedule recurring scripts. For a production cleanup script, I include input validation and a preview step before deleting anything.


# 7. How would you write a script to find files older than seven days and delete them?

### Answer

I would use the Linux `find` command. First, I would display the files to make sure I am selecting the correct ones. Then I would delete the matching files.

```bash
#!/bin/bash
DIR="/tmp/test"  # Folder where I will look for old files.
find "$DIR" -type f -mtime +7 -print  # First list files older than seven days.
# Review the list before deleting anything.
find "$DIR" -type f -mtime +7 -delete  # Delete only after the list is confirmed.
```

In this script:
- `DIR` is the folder I want to clean. I replace the example path with the actual folder.
- `find` searches for files in that folder.
- `-type f` selects files only, not directories.
- `-mtime +7` selects files older than seven days.
- `-print` displays the matching files.
- `-delete` removes the matching files.

In a real environment, I would check the displayed file list first and confirm the correct directory before running the delete command.


# 8. Why are you switching jobs?

### Answer

I’m grateful for the experience I’ve gained at TCS, especially in infrastructure operations, Linux, AWS and production support. At this stage, I want to move into a role where I can work more deeply on cloud platforms, automation, Kubernetes, DevOps and service reliability. I’m looking for an opportunity with broader engineering ownership, larger-scale systems and more scope to improve automation and operational processes. It is mainly a career-growth decision.


# 9. Are you currently in Bangalore or Whitefield?

### Answer

I’m currently based in Pune. I’m comfortable relocating to Bengaluru and working from the Whitefield office for this role.

*Use this answer only if Pune is still your current base. Update it if your location has changed.*


# 10. Are you working from home or from the office?

### Answer

The resume does not state my current office or work-from-home arrangement, so I would confirm the current arrangement accurately rather than assume. I am happy to discuss the work model and office requirements for this role.

# 11. Do you have the AWS Certified Solutions Architect certification?

### Answer

Yes. I cleared the AWS Certified Solutions Architect – Associate exam, SAA-C03, on 21 November 2026.


# 12. If an offer is provided, how soon can you join? Is it three months or two months?

### Answer

It is not three months or two months at this stage. I have approximately one month remaining in my notice period, so I can join after my confirmed last working day. I can check whether an earlier release is possible, but I would confirm that only after getting approval from my current employer.


# 13. Have you submitted your resignation papers and are you currently searching for a job?

### Answer

Yes. I have submitted my resignation and I’m currently serving my notice period. I’m actively exploring suitable opportunities, and I have approximately one month remaining before my expected release.


# 14. Have you worked with Kubernetes?

### Answer

Yes. I have worked with Kubernetes, mainly in application deployment and workload-support activities. My exposure includes Pods, Deployments, Services, namespaces, configuration, Helm-based deployments and checking workload health. I have also supported Kubernetes workloads on EKS.

These are some simple commands I use while checking a Pod:

```bash
# Show Pods in all namespaces
kubectl get pods -A  # List a Kubernetes resource.

# Show details of one Pod
kubectl describe pod <pod-name> -n <namespace>  # Show details and events.

# Show logs from one Pod
kubectl logs <pod-name> -n <namespace>  # Read the container logs.

# Show recent events in a namespace
kubectl get events -n <namespace>  # List a Kubernetes resource.
```

I use these commands to check whether a Pod is running, why it may not be starting, and whether the application is showing errors.


# 15. What is a Kubelet?

### Answer

Kubelet is the node-level agent that runs on every Kubernetes worker node. It receives the Pod specification for that node and makes sure the required containers are running and healthy. It also performs container health probes, reports node and Pod status to the control plane, and works with the container runtime to manage the container lifecycle.

In simple terms, the scheduler decides which node should run a Pod, and the kubelet on that node makes sure the Pod's containers are running as specified.


# 16. What is a Pod and what is a container? What is the difference between them?

### Answer

A **container** is the running, isolated application process along with its dependencies. A **Pod** is the smallest deployable unit in Kubernetes and provides the environment in which one or more containers run.

The main difference is that Kubernetes schedules and manages Pods, not individual containers directly. Containers inside the same Pod share the Pod's network identity and can share configured storage volumes. They are normally placed together when they need to work closely, for example, an application container and a supporting sidecar container.

A Pod can contain one container or multiple containers, but in many applications a Pod has one main application container.


# 17. Do you know what a Readiness Probe is? What does it do?

### Answer

A Readiness Probe checks whether an application inside a Pod is ready to receive traffic. Kubernetes keeps checking it during the Pod's lifecycle.

For example, a Java application may take time to start and connect to its required dependencies. Until its readiness check succeeds, Kubernetes does not send normal Service traffic to that Pod. If the check later fails, the Pod is removed from the matching Service endpoints until it becomes ready again.

The important difference is that a failed readiness probe does not restart the container. A liveness probe is used to decide when a container should be restarted.


# 18. Assume an application is down and the team wants to move it from one data centre to another in an active-active setup. What checks would you perform?

### Answer

First, I would confirm the impact and understand whether the issue is limited to data centre A or whether there is a common application or dependency problem. In an active-active setup, both data centres may already be serving traffic, so I would not assume that data centre B can automatically handle all traffic from A.

I would check these areas:

1. **Application health:** Confirm that the application instances, Pods, services and load-balancer targets in data centre B are healthy and running the expected version and configuration.
2. **Data consistency:** Check database replication health and lag, storage synchronization, and whether the application can safely process writes in B. Confirm the approved RPO and the authoritative data source. Avoid split-brain or conflicting writes.
3. **Capacity:** Check whether B can take the existing traffic from A in addition to its own traffic. Review peak request rate, concurrent sessions, CPU, memory, Pod and node capacity, database connections, network throughput and downstream limits.
4. **Connectivity and dependencies:** Verify DNS or global traffic routing, load balancers, firewall/security rules, application-to-database connectivity, secrets, certificates and external integrations.
5. **Failover controls:** Confirm the runbook, approvals, traffic-shift method, rollback path and the people responsible for the change.
6. **Monitoring:** Make sure alerts and dashboards are available for both data centres so the team can observe the result immediately.

Once the target site and data are confirmed ready, I would move traffic using the approved routing method, monitor the application and business transactions, and keep the rollback option available. I would not consider the failover successful just because the servers or Pods are running.


# 19. Before initiating failover, what pre-checks would you perform in the other data centre?

### Answer

Before failover, I would confirm that the recovery data centre is genuinely ready to take production traffic:

- **Compute and Kubernetes:** Nodes are healthy, Pods are running, required replicas are available, and there is no CPU, memory or storage pressure.
- **Application readiness:** The correct application version, configuration maps, secrets and certificates are present. Health checks and critical APIs pass.
- **Database and storage:** Replication is healthy, replication lag is within the approved limit, required data is available, and the write/leader arrangement is understood.
- **Network and routing:** DNS, load balancer, firewall rules, routes and connectivity to required services are working.
- **Dependencies:** Authentication, payment or other downstream services, messaging, cache and external integrations are reachable as required by the application.
- **Security and access:** IAM or service identities, permissions, encryption keys and certificates are valid in the target site.
- **Capacity and limits:** The target has enough compute, network, database and service capacity for the expected load, including headroom. Autoscaling limits and cloud quotas must not block expansion.
- **Operations:** Monitoring, alert routing, runbooks, access, incident contacts and rollback steps are ready.

I would also confirm the service's approved RTO and RPO and make sure the failover procedure has been tested. A recovery site should not be treated as ready based only on a successful ping or a green infrastructure dashboard.


# 20. If traffic moves from data centre A to data centre B, would you check the exact size and capacity of the load, given that all traffic will shift?

### Answer

Yes, absolutely. I would calculate the load that data centre B will receive before shifting traffic. I would not use only the average traffic figure. I would check peak requests per second, concurrent users or sessions, request mix and the current traffic already handled by B.

Then I would compare the combined load against the available capacity at every layer:

- Application replicas or Pods, CPU and memory.
- Worker-node capacity and autoscaling limits.
- Load balancer and network throughput.
- Database connections, CPU, IOPS and storage performance.
- Cache, queues and other downstream service limits.

I would also retain headroom for traffic spikes and the failure of another component. If the architecture and incident conditions allow it, I would shift traffic in controlled stages while watching latency, error rates, saturation and business transaction health. If B cannot safely support the full load, I would raise that risk before routing all traffic there and agree on a safe scaling or traffic-management plan.


# 21. What would you do if you needed to increase the load or capacity in the other data centre?

### Answer

I would first identify which layer is the bottleneck rather than increasing everything blindly.

For the application layer, I can increase the number of Pod replicas and use a Horizontal Pod Autoscaler where the workload and metrics support it. If the existing worker nodes do not have enough resources, I would add node capacity or increase the node group's capacity using the approved autoscaling mechanism. I would also check whether maximum replica counts, node-group limits, IP availability or cloud quotas could prevent scaling.

I would then check the database and downstream services. Increasing application replicas can also increase database connections and requests to dependent services, so those components must have enough capacity too. I would verify database connection limits, CPU, IOPS, cache capacity, messaging backlog and network throughput.

For a planned event, I would prefer to pre-scale and validate the recovery site before a failover. During an incident, I would make only approved changes, monitor the effect after each step and avoid creating a second outage by overloading a downstream dependency.


# 22. How many dashboards are you monitoring? Are you watching them continuously, or do alerts come to you for investigation?

### Answer

I use multiple dashboards based on the service and environment. The main views cover application health and API performance, Kubernetes or infrastructure health, AWS resources, and database or dependency health. I use Grafana and Prometheus for metrics and dashboards, CloudWatch for AWS monitoring, and Nagios for relevant infrastructure alerts.

I do not sit and watch every dashboard continuously. Monitoring alerts are the primary way an issue is brought to our attention. During my shift, I also perform routine health checks and review the key dashboards. When an alert comes in, I open the relevant dashboard, check the time window and affected service, correlate it with logs and recent changes, and then investigate.

The exact number of dashboards depends on the application and environment, so I would give the interviewer the actual count configured in my current team rather than guessing a number.

---

## Accuracy Notes

- The profile, AWS certification exam date and approximately one month of remaining notice are aligned with the latest supplied resume.
- The last working day and exact number of dashboards were not stated in the supplied sources. Replace the last-working-day placeholder and use the actual dashboard count if asked.
- The resume lists Pune as the current location. Update the location answer if that has changed before the interview.
- Kubernetes, monitoring, Linux scripting and AWS operations answers are based on the supplied resume and interview-coaching material. The active-active data-centre scenario is a technical interview response, not a claim that the candidate personally executed a real data-centre failover.
- Do not claim a specific production failover, RTO, RPO, peak traffic figure, dashboard count or incident outcome unless it is confirmed from your actual environment.

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
