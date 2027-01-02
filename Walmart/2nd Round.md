# Interview Questions : Walmart – 2nd Round

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

## Questions

1. This is your second round, correct? Did Ram conduct your first round?
2. You are currently with Tata Consultancy Services, and your client is SAP, correct?
3. Is TCS your first company?
4. You are currently in your notice period. What is the reason?
5. How many days have you completed in your notice period?
6. Briefly describe your day-to-day tasks at TCS/SAP. What types of tickets do you receive, and what does your work look like?
7. Describe a recent automation you completed. What steps did you take, and what was the outcome?
8. What exactly did you create in that automation?
9. Log rotation already runs through cron on servers. What was your actual task in the automation, and what did you create beyond that existing process?
10. Can you give more clarity on exactly what the automation task was?
11. Which Python function did you use for that project?
12. Do you have experience with Kubernetes? Is that hands-on or theoretical experience?
13. What is the difference between a StatefulSet and a Deployment?
14. Where would you use a StatefulSet, and where would you use a Deployment?
15. Why do we use a StatefulSet for a database?
16. An application is returning HTTP 503 Service Unavailable. What would you check, and what could cause it?
17. What could cause the OOM issue you mentioned, and how would you fix it?
18. Would you be able to write a Kubernetes Deployment YAML file on the spot?
19. Create a Deployment YAML for three replicas using the Nginx image and port 80.
20. Do you know the different types of Kubernetes Services? Can you name one or two?
21. What is the main difference between ClusterIP and NodePort?
22. Where would you use ClusterIP, and where would you use NodePort?
23. Do you have any understanding of databases?
24. Database CPU is at 90%. What could cause it, and what initial checks would you perform before engaging the database team?
25. Assume a P1 incident is in progress and you are the Incident Commander or Incident Manager. What are your actions in the first 15 minutes of the incident call?
26. What else would you do as the Incident Manager?
27. What steps would you take for mitigation or recovery of the incident?
28. Do you have cloud experience as well?
29. An AWS EC2 VM is healthy and there are no alerts, but the application on it is unreachable to customers. What troubleshooting steps would you take?
30. The load balancer is fine, the VM is healthy, its load is fine and the application is running, but users get a URL timeout. What would you check next?
31. How would you investigate the problem at the network layer?
32. What exactly would you check in the Security Group?
33. What else would you check at the VPC level?
34. What is your understanding of Security Groups versus Network ACLs? Can you explain the difference?
35. Can you explain and draw a simple three-tier architecture, showing the path from a customer request through the application and back?
36. When you type www.google.com in a browser and press Enter, what happens in the background until the Google page appears?
37. What is a proxy server?
38. Where are proxy servers used, and how would you configure one for a VM in your environment?
39. If the network team configures a proxy server for the VM, what is its use and where is it placed?
40. What is the advantage of using a proxy server?
41. Have you ever used Squid Proxy?
42. What is the difference between HTTP 4xx and 5xx errors?

## Interview Questions Category wise

### 1. Introduction / HR / Notice Period
1. This is your second round, correct? Did Ram conduct your first round?
2. You are currently with Tata Consultancy Services, and your client is SAP, correct?
3. Is TCS your first company?
4. You are currently in your notice period. What is the reason?
5. How many days have you completed in your notice period?

### 2. TCS Day-to-Day Work / Automation
6. Briefly describe your day-to-day tasks at TCS/SAP. What types of tickets do you receive, and what does your work look like?
7. Describe a recent automation you completed. What steps did you take, and what was the outcome?
8. What exactly did you create in that automation?
9. Log rotation already runs through cron on servers. What was your actual task in the automation, and what did you create beyond that existing process?
10. Can you give more clarity on exactly what the automation task was?
11. Which Python function did you use for that project?

### 3. Kubernetes / Containers
12. Do you have experience with Kubernetes? Is that hands-on or theoretical experience?
13. What is the difference between a StatefulSet and a Deployment?
14. Where would you use a StatefulSet, and where would you use a Deployment?
15. Why do we use a StatefulSet for a database?
16. An application is returning HTTP 503 Service Unavailable. What would you check, and what could cause it?
17. What could cause the OOM issue you mentioned, and how would you fix it?
18. Would you be able to write a Kubernetes Deployment YAML file on the spot?
19. Create a Deployment YAML for three replicas using the Nginx image and port 80.
20. Do you know the different types of Kubernetes Services? Can you name one or two?
21. What is the main difference between ClusterIP and NodePort?
22. Where would you use ClusterIP, and where would you use NodePort?

### 4. Databases / Incident Management
23. Do you have any understanding of databases?
24. Database CPU is at 90%. What could cause it, and what initial checks would you perform before engaging the database team?
25. Assume a P1 incident is in progress and you are the Incident Commander or Incident Manager. What are your actions in the first 15 minutes of the incident call?
26. What else would you do as the Incident Manager?
27. What steps would you take for mitigation or recovery of the incident?

### 5. AWS / Network Troubleshooting / Proxy
28. Do you have cloud experience as well?
29. An AWS EC2 VM is healthy and there are no alerts, but the application on it is unreachable to customers. What troubleshooting steps would you take?
30. The load balancer is fine, the VM is healthy, its load is fine and the application is running, but users get a URL timeout. What would you check next?
31. How would you investigate the problem at the network layer?
32. What exactly would you check in the Security Group?
33. What else would you check at the VPC level?
34. What is your understanding of Security Groups versus Network ACLs? Can you explain the difference?
35. Can you explain and draw a simple three-tier architecture, showing the path from a customer request through the application and back?
36. When you type www.google.com in a browser and press Enter, what happens in the background until the Google page appears?
37. What is a proxy server?
38. Where are proxy servers used, and how would you configure one for a VM in your environment?
39. If the network team configures a proxy server for the VM, what is its use and where is it placed?
40. What is the advantage of using a proxy server?
41. Have you ever used Squid Proxy?
42. What is the difference between HTTP 4xx and 5xx errors?

# 🎯 Summary Insight

This round moved from HR and work experience into practical DevOps and production support. The main areas were daily ticket handling, scripting, Kubernetes, database performance, P1 incident management, AWS connectivity troubleshooting, VPC security and proxy concepts. Strong answers should explain a clear troubleshooting order, identify what you personally own, and avoid claiming unverified automation, production incidents or tools.

# Answers

# 1. This is your second round, correct? Did Ram conduct your first round?

### Answer

Yes, this is my second round. Ram conducted my first round.

# 2. You are currently with Tata Consultancy Services, and your client is SAP, correct?

### Answer

My current employer is Tata Consultancy Services, and my role is AWS Dev Operations Engineer in Cloud Infrastructure Operations. The resume I am using does not name the client, so I would confirm that client detail separately rather than add an unverified detail to my profile.

*The question is preserved as asked; do not confirm the SAP client based on this resume alone.*

# 3. Is TCS your first company?

### Answer

My current resume lists Tata Consultancy Services from April 2021 to the present. It does not provide a complete earlier-employment history, so I would confirm my full work history before giving a yes-or-no answer about whether TCS was my first company.

# 4. You are currently in your notice period. What is the reason?

### Answer

I decided to resign because I want to move towards a role with a stronger focus on AWS, DevOps, automation and cloud infrastructure. I am grateful for the experience I gained at TCS, but I felt this was the right time to look for the next step in my career.

# 5. How many days have you completed in your notice period?

### Answer

I am currently serving my notice period, and my latest resume states that approximately one month remains. I can confirm the exact number of completed days and my final working date from the formal HR record.

# 6. Briefly describe your day-to-day tasks at TCS/SAP. What types of tickets do you receive, and what does your work look like?

### Answer

My day-to-day work is focused on AWS DevOps and cloud infrastructure operations. I support AWS infrastructure provisioning and operations, including compute, networking, identity and storage services. I work with Terraform and CloudFormation for infrastructure changes, and support application build and deployment workflows using Git, Maven, Jenkins and GitLab CI/CD. I also support Docker and Kubernetes deployments with Helm, monitor infrastructure and applications with CloudWatch, Prometheus, Grafana and Nagios, and use Bash, Python and cron for system-administration automation.

From an operations perspective, I handle infrastructure incidents, service requests and change tickets through ServiceNow and JIRA. My V8 resume also includes ServiceNow platform development. I review the impact and priority, check system and application health, investigate logs and monitoring data, carry out approved actions, coordinate with Development and QA when needed, and record the validation result before closing the ticket.

*This answer describes the responsibilities listed in the current resume; it does not assume a named client or project.*

# 7. Describe a recent automation you completed. What steps did you take, and what was the outcome?

### Answer

My resume confirms that I have used Bash and Python to automate system-administration tasks, but it does not name one specific automation project or a measured outcome. In an interview, I would choose a genuine script I personally worked on and explain what was done manually, what I automated, the checks and output, how I tested it, and the actual result. A filesystem-usage report or service-health check can be discussed as an example only if it is something I really built; I would not present an illustrative example as completed work.

# 8. What exactly did you create in that automation?

### Answer

I would describe the exact script I personally created, including its input, the checks it performs, the output it produces and how I validated it. The current resume confirms Bash and Python automation generally, but it does not identify a specific script. The disk-usage report mentioned as an example in preparation material is not a confirmed personal project unless I verify that it is accurate.

# 9. Log rotation already runs through cron on servers. What was your actual task in the automation, and what did you create beyond that existing process?

### Answer

I would separate the existing server process from the part I personally worked on. The resume confirms that I have used cron/crontab and Bash/Python automation, but it does not say that I created or changed the existing log-rotation job. I would explain the additional script or check I actually implemented, and I would not claim ownership of the existing logrotate or cron configuration unless I had done that work.

# 10. Can you give more clarity on exactly what the automation task was?

### Answer

I would give the actual task from my work and explain its purpose, inputs, processing steps, output and validation. The resume confirms system-administration automation using Bash and Python, but it does not specify a particular file-reporting task. I would not describe the illustrative disk-usage example as a completed project unless I can confirm that I personally built it.

# 11. Which Python function did you use for that project?

### Answer

The exact functions depend on the script I actually wrote. For a simple file or folder-check example, Python functions such as `os.listdir()`, `os.path.join()`, `os.path.isfile()`, `os.path.getsize()` and `os.path.getmtime()` can be used. These are technical examples, not a claim that every one of them appeared in my own script. I would name only the functions I genuinely used.

# 12. Do you have experience with Kubernetes? Is that hands-on or theoretical experience?

### Answer

Yes, I have hands-on experience supporting Kubernetes workloads and application deployments. I have worked with Pods, Deployments, Services, namespaces and Helm-based deployments, including workloads on EKS.

My work includes checking Pod health, reviewing logs and events, and helping troubleshoot deployment or application issues. I would describe my experience as hands-on workload and deployment support, rather than claiming that I independently administer every part of the Kubernetes platform.

# 13. What is the difference between a StatefulSet and a Deployment?

### Answer

A **Deployment** is mainly used for stateless applications. Its Pods are interchangeable, so Kubernetes can replace or recreate them without needing to keep the same Pod identity.

A **StatefulSet** is used for applications that need a stable identity and persistent storage. Each Pod gets a predictable name and can keep its associated persistent volume.

For example, I would normally use a Deployment for a web application and consider a StatefulSet for a database or another stateful service.

# 14. Where would you use a StatefulSet, and where would you use a Deployment?

### Answer

I would use a **Deployment** for stateless applications such as web frontends, REST APIs and application services. These Pods can be replaced by new Pods without keeping the same identity.

I would use a **StatefulSet** for applications that need stable Pod names, stable network identity or persistent storage. Examples include database clusters and some distributed systems.

The choice depends on the application's storage and identity requirements.

# 15. Why do we use a StatefulSet for a database?

### Answer

A database may need a stable identity and persistent storage. StatefulSet gives each Pod a predictable name and can associate it with its own PersistentVolumeClaim.

For example, database Pods can have stable identities such as `db-0` and `db-1`, and their storage can remain associated with them when Pods are recreated.

This helps manage stateful workloads. But StatefulSet alone does not provide database replication, backup or data consistency. Those still need to be configured by the database solution.

# 16. An application is returning HTTP 503 Service Unavailable. What would you check, and what could cause it?

### Answer

HTTP 503 means the service is temporarily unable to handle the request. I would trace the request from the load balancer to the application.

My first checks would be:

1. Check the load balancer target health.
2. Check whether the Kubernetes Pods are running and Ready.
3. Check whether the Service has healthy endpoints.
4. Review application logs for errors.
5. Check CPU, memory and restart count.
6. Check database or other backend dependencies.
7. Check whether a recent deployment or configuration change caused the issue.

Simple commands:

```bash
# Show Pods in the namespace
kubectl get pods -n <namespace>  # List a Kubernetes resource.

# Show Services in the namespace
kubectl get services -n <namespace>  # List a Kubernetes resource.

# Show details and events for one Pod
kubectl describe pod <pod-name> -n <namespace>  # Show details and events.

# Show application logs from one Pod
kubectl logs <pod-name> -n <namespace>  # Read the container logs.
```

I would identify which layer is returning the 503 before restarting anything.

# 17. What could cause the OOM issue you mentioned, and how would you fix it?

### Answer

OOM means Out Of Memory. It can happen when a container uses more memory than its configured limit.

Possible causes are:

- The memory limit is too low.
- The application has a memory leak.
- Traffic has increased suddenly.
- The application loads too much data into memory.
- Too many requests or background jobs are running together.

I would check the Pod status, previous logs, current memory usage and historical monitoring. If the memory limit is genuinely too low, I would request an approved increase. If memory keeps growing, I would work with the development team to investigate a possible memory leak.

Simple commands:

```bash
# Check Pod status and restart count.
kubectl get pods -n <namespace> # List Pods and restarts.

# Check why the Pod stopped.
kubectl describe pod <pod-name> -n <namespace> # Show events and termination reason.

# Check Pod memory usage.
kubectl top pod <pod-name> -n <namespace> # Show CPU and memory.

# Check logs from the previous container.
kubectl logs <pod-name> -n <namespace> --previous # Read previous container logs.
```

I would not simply increase memory without checking the reason.

# 18. Would you be able to write a Kubernetes Deployment YAML file on the spot?

### Answer

Yes. I can write a basic Deployment YAML with the image name, replica count, labels and container port. I would first confirm the application name, image and port.

# 19. Create a Deployment YAML for three replicas using the Nginx image and port 80.

### Answer

I would write a simple YAML like this:

```yaml
apiVersion: apps/v1  # Use the apps API.
kind: Deployment  # Create a Deployment.
metadata:  # Set the Deployment details.
  name: nginx-deployment  # Name this Deployment.
spec:  # Set the desired state.
  replicas: 3  # Run three Pods.
  selector:  # Select the Pods managed by this Deployment.
    matchLabels:  # Match the label below.
      app: nginx  # Use app=nginx.
  template:  # Define each Pod.
    metadata:  # Set Pod details.
      labels:  # Add a Pod label.
        app: nginx  # Match the selector above.
    spec:  # Set container details.
      containers:  # List the containers.
        - name: nginx  # Name the container.
          image: nginx  # Use the Nginx image.
          ports:  # List container ports.
            - containerPort: 80  # Nginx listens on port 80.
```

The important point is that `matchLabels` and the Pod template label must match.

# 20. Do you know the different types of Kubernetes Services? Can you name one or two?

### Answer

Yes. The main Kubernetes Service types are:

1. **ClusterIP:** Used for internal communication inside the cluster.
2. **NodePort:** Opens a port on each worker node.
3. **LoadBalancer:** Exposes the Service through an external load balancer.
4. **ExternalName:** Maps the Service name to an external DNS name.

# 21. What is the main difference between ClusterIP and NodePort?

### Answer

**ClusterIP** is used for communication inside the Kubernetes cluster. It is not directly reachable from outside the cluster.

**NodePort** opens a port on each worker node, so traffic can reach the Service using a node IP and that port.

In simple words, ClusterIP is internal access, while NodePort allows access through a worker node.

# 22. Where would you use ClusterIP, and where would you use NodePort?

### Answer

I would use **ClusterIP** when one application needs to communicate with another application inside Kubernetes. For example, a frontend Pod can call a backend Service using its internal Service name.

I would use **NodePort** mainly for testing or when an external load-balancing setup specifically needs to reach the worker nodes on a fixed port.

For a normal production application on AWS, I would generally use a LoadBalancer or Ingress-based approach instead of exposing NodePort directly to users.

# 23. Do you have any understanding of databases?

### Answer

Yes. I have working knowledge of relational and NoSQL databases. I understand basic database connectivity, users and permissions, tables, queries and connections.

My technical exposure includes MySQL, PostgreSQL, MongoDB Atlas and Redis. From an infrastructure operations perspective, I check database availability, CPU, storage, connections and application connectivity. For deep query tuning or database-level changes, I coordinate with the DBA team.

# 24. Database CPU is at 90%. What could cause it, and what initial checks would you perform before engaging the database team?

### Answer

High database CPU can happen because of heavy queries, missing indexes, too many connections, inefficient joins, batch jobs or a sudden increase in application traffic.

Before engaging the DBA team, I would:

1. Check whether CPU increased suddenly or has been high for some time.
2. Check active database connections.
3. Check slow or long-running queries, if access is available.
4. Check whether a new application release or batch job started.
5. Check storage and I/O metrics.
6. Check application traffic and connection-pool usage.
7. Share the time, affected application and evidence with the DBA team.

I would not kill database queries or change database parameters without approval. I would share the findings so the DBA team can investigate further.

# 25. Assume a P1 incident is in progress and you are the Incident Commander or Incident Manager. What are your actions in the first 15 minutes of the incident call?

### Answer

In the first 15 minutes, my priority is to organize the response and reduce customer impact.

**First five minutes:**

1. Confirm the P1 severity and understand the business impact.
2. Open the incident bridge and update the incident record.
3. Identify the affected application and services.
4. Assign technical owners to investigate each area.
5. Ask one person to maintain the incident timeline.

**Next ten minutes:**

1. Bring in the application, infrastructure, database, network and security teams as required.
2. Ask teams to share facts and findings.
3. Identify the safest immediate mitigation.
4. Assign an owner to every action.
5. Send a clear status update to stakeholders.

As Incident Commander, I coordinate the teams and decisions. I do not try to perform every technical investigation myself.

# 26. What else would you do as the Incident Manager?

### Answer

Apart from coordinating the technical teams, I would:

- Send regular updates to business and management stakeholders.
- Maintain the incident timeline and decision log.
- Track actions, owners and status.
- Bring in additional teams or vendor support when required.
- Make sure teams do not perform conflicting or unapproved changes.
- Keep communication clear and focused on service restoration.
- Arrange the post-incident review and track corrective actions.

# 27. What steps would you take for mitigation or recovery of the incident?

### Answer

I would first understand the impact and identify the likely failure area. Then I would select the safest mitigation based on the evidence.

Possible actions include:

1. Roll back a recent faulty deployment.
2. Restore a failed service or dependency.
3. Increase capacity if the system is overloaded and downstream systems can handle it.
4. Shift traffic to a healthy site if the recovery plan allows it.
5. Disable a faulty feature if there is an approved method.

After mitigation, I would check application health, error rates and customer-facing functionality. For business-critical transactions, I would also confirm pending or uncertain transaction status before retrying requests.

Once the service is restored, I would document the root cause and preventive actions.

# 28. Do you have cloud experience as well?

### Answer

Yes. I have experience with AWS cloud operations. I have worked with EC2, VPC, IAM, S3, EBS, load balancers, Auto Scaling, EKS and CloudWatch.

My responsibilities include infrastructure provisioning and support, compute and storage operations, access management, networking, monitoring and troubleshooting. I have also used Terraform and CloudFormation for infrastructure changes.

# 29. An AWS EC2 VM is healthy and there are no alerts, but the application on it is unreachable to customers. What troubleshooting steps would you take?

### Answer

A healthy EC2 instance does not always mean that the application is reachable. I would trace the request path.

1. **Confirm the issue:** Check the URL, error message and whether all customers are affected.
2. **DNS:** Check whether the domain resolves to the correct load balancer or endpoint.
3. **Load balancer:** Check listener rules, target health and health-check port.
4. **Security Group:** Confirm that the load balancer can reach the EC2 application port.
5. **Application:** Check whether the application is running and listening on the expected port.
6. **Server firewall:** Check whether the operating-system firewall is blocking the port.
7. **Logs:** Review application and web-server logs.
8. **Dependencies:** Check database and other backend services.

I would test locally on the instance first, then from another host in the VPC, and finally from an external client. This helps identify where the connection is failing.

# 30. The load balancer is fine, the VM is healthy, its load is fine and the application is running, but users get a URL timeout. What would you check next?

### Answer

I would check the full connection path instead of assuming that a running application is reachable.

I would check:

1. Whether DNS resolves the URL to the correct load balancer.
2. Whether the load balancer forwards to the correct target, port and path.
3. Whether the application is listening on the expected network interface and port, not only on localhost.
4. Whether the Security Group allows traffic from the load balancer to the EC2 instance.
5. Whether the Network ACL and route table allow forward and return traffic.
6. Whether the operating-system firewall is blocking the port.
7. Whether TLS certificates and HTTPS settings are correct.
8. Whether the application is waiting on a slow database or another backend service.

I would test with `curl` from the VM and from another host in the VPC. The result helps narrow down whether the issue is DNS, network, TLS, load balancer or application-related.

# 31. How would you investigate the problem at the network layer?

### Answer

I would follow the traffic path from the client to the application.

1. Check DNS resolution.
2. Confirm the source IP, destination IP and destination port.
3. Check route tables for the source and destination subnets.
4. Check Security Group rules.
5. Check Network ACL inbound and outbound rules.
6. Check whether the required Internet Gateway, NAT Gateway or private route is available.
7. Review VPC Flow Logs for accepted or rejected traffic.
8. Use AWS Reachability Analyzer when I need to identify a blocked network path.

Simple commands:

```bash
# Check DNS resolution.
nslookup example.com # Resolve the domain.

# Check whether TCP port 443 is reachable.
nc -vz <server-ip> 443 # Test the TCP connection.

# Check the HTTPS response.
curl -v https://example.com # Show connection and HTTP details.
```

I would compare the results from the client, application VM and load balancer path to isolate the failing network hop.

# 32. What exactly would you check in the Security Group?

### Answer

I would check whether the correct Security Group is attached to the EC2 network interface and whether the rules allow the required traffic.

For example, if an Application Load Balancer sends requests to an application on port 8080:

- The EC2 Security Group should allow inbound TCP 8080 from the ALB Security Group.
- The ALB Security Group should allow inbound HTTPS 443 from the approved client sources.
- Outbound rules should allow the required connections to the application and its dependencies.
- SSH access, if needed, should be limited to an approved administrator source.

I would verify the protocol, port and source. I would avoid opening all ports to `0.0.0.0/0`.

# 33. What else would you check at the VPC level?

### Answer

At the VPC level, I would check:

- **Subnets:** Confirm the EC2 instance and load balancer are in the correct subnets.
- **Route tables:** Confirm the required routes are present.
- **Internet Gateway:** Check it for public internet access.
- **NAT Gateway:** Check it when private instances need outbound internet access.
- **Network ACLs:** Check inbound and outbound rules for the subnets.
- **VPC DNS:** Confirm DNS resolution is enabled and working.
- **Connectivity:** Check VPC peering, Transit Gateway or VPN routes if another network is involved.
- **Flow Logs:** Check whether traffic is accepted or rejected.

I would also check for incorrect or overlapping CIDR ranges when connected networks are involved.

# 34. What is your understanding of Security Groups versus Network ACLs? Can you explain the difference?

### Answer

Both are used to control network traffic in AWS, but they work at different levels.

| Security Group | Network ACL |
|---|---|
| Works at the instance or network-interface level. | Works at the subnet level. |
| It is stateful. | It is stateless. |
| Supports allow rules only. | Supports allow and deny rules. |
| Return traffic is automatically allowed for an allowed connection. | Return traffic must also be allowed by the rules. |

In simple words, Security Groups protect the individual instance, while Network ACLs provide an additional traffic-control layer for the subnet.

# 35. Can you explain and draw a simple three-tier architecture, showing the path from a customer request through the application and back?

### Answer

A three-tier architecture has three main layers: presentation, application and database.

```text
Customer / Browser
        |
        v
       DNS
        |
        v
  Load Balancer
        |
        v
 Presentation Tier
        |
        v
 Application Tier
        |
        v
   Database Tier
        |
        v
 Application Response
        |
        v
  Load Balancer
        |
        v
 Customer / Browser
```

1. **Presentation tier:** The user-facing layer, such as a website.
2. **Application tier:** Runs the business logic and processes requests.
3. **Database tier:** Stores and retrieves application data.

In AWS, the load balancer is commonly placed in public subnets, while the application and database tiers are kept in private subnets where possible. The database should not be directly exposed to the internet.

# 36. When you type www.google.com in a browser and press Enter, what happens in the background until the Google page appears?

### Answer

Several steps happen in the background:

1. **Browser check:** The browser checks whether it already has the DNS information cached.
2. **DNS lookup:** If needed, it asks a DNS resolver to find the IP address for `www.google.com`.
3. **Connection:** The browser connects to the resolved Google server.
4. **TLS handshake:** For HTTPS, the browser and server establish an encrypted connection and validate the certificate.
5. **HTTP request:** The browser sends a request asking for the Google page.
6. **Server processing:** Google's front-end infrastructure receives the request and prepares the response.
7. **Response:** The server sends the page content and required resources.
8. **Rendering:** The browser downloads the resources, builds the page and displays it.

In simple words, DNS finds the server, the connection reaches it, HTTPS secures the communication, and the browser displays the response.

# 37. What is a proxy server?

### Answer

A proxy server acts as an intermediate server between a client and another server.

For example, when an EC2 instance needs to access an external website, it can send the request through a company proxy instead of connecting directly to the internet.

Two common types are:

- **Forward proxy:** Handles requests from internal users or servers going to external destinations.
- **Reverse proxy:** Sits in front of application servers and forwards incoming customer requests to the correct backend.

# 38. Where are proxy servers used, and how would you configure one for a VM in your environment?

### Answer

Proxy servers are commonly used in corporate networks to control and monitor outbound internet access.

For a Linux VM, I would configure the approved proxy address and port in the operating-system or application environment. For example:

```bash
# Set the HTTP proxy for the current shell
export http_proxy="http://proxy.company.local:3128"  # Set an environment variable.

# Set the HTTPS proxy for the current shell
export https_proxy="http://proxy.company.local:3128"  # Set an environment variable.

# Bypass the proxy for local and internal addresses
export no_proxy="localhost,127.0.0.1,.company.local"  # Set an environment variable.
```

These commands apply to the current shell. For a permanent setup, I would use the approved system or application configuration and restart the required service if needed.

I would confirm the proxy hostname, port, authentication and allowed destinations with the network team. I would not guess the proxy address.

# 39. If the network team configures a proxy server for the VM, what is its use and where is it placed?

### Answer

In this case, it is usually a **forward proxy**. It is placed between the internal VM and external internet destinations.

The VM sends its outbound request to the proxy. The proxy checks the request against company rules and then forwards it to the external website or service.

This allows the network team to apply central access policies, logging and filtering instead of allowing every VM to access the internet directly.

# 40. What is the advantage of using a proxy server?

### Answer

The main advantages are:

- **Security:** Controls which external websites or services can be accessed.
- **Central management:** The network team can manage outbound access from one place.
- **Logging:** Helps track outbound requests for investigation and audit.
- **Filtering:** Can block unwanted or unsafe destinations.
- **Caching:** Can reduce repeated downloads when caching is enabled.
- **IP protection:** External services may see the proxy's address instead of the VM's direct address.

A proxy should still have proper access rules and monitoring.

# 41. Have you ever used Squid Proxy?

### Answer

I understand what Squid Proxy is, but I have not managed Squid Proxy hands-on in my production environment.

Squid is a proxy server commonly used as a forward proxy for controlling and caching web traffic. I understand its basic purpose and how a VM can be configured to send outbound HTTP and HTTPS requests through a proxy.

I would be comfortable learning the environment-specific Squid configuration and access rules.

# 42. What is the difference between HTTP 4xx and 5xx errors?

### Answer

**4xx errors** usually mean there is a problem with the request from the client.

Examples:
- `400 Bad Request`: The request is invalid.
- `401 Unauthorized`: Authentication is missing or invalid.
- `403 Forbidden`: The client is not allowed to access the resource.
- `404 Not Found`: The requested URL or resource was not found.

**5xx errors** mean the server or a gateway could not successfully handle a valid request.

Examples:
- `500 Internal Server Error`: An unexpected server-side error occurred.
- `502 Bad Gateway`: A gateway received an invalid response from an upstream server.
- `503 Service Unavailable`: The service is temporarily unable to handle requests.
- `504 Gateway Timeout`: A gateway did not receive a response from the upstream server in time.

In troubleshooting, I first identify which component generated the response: the client, proxy, load balancer, web server or application.

---

## Accuracy Notes

- The latest resume supports a DevOps and Cloud Infrastructure Engineer profile with 5+ years of experience; TCS since April 2021; AWS Dev Operations Engineer in Cloud Infrastructure Operations; AWS, Terraform, CloudFormation, CI/CD, Docker, Kubernetes/Helm, monitoring, Linux operations and Bash/Python automation; and AWS Solutions Architect – Associate exam cleared on 21 November 2026.
- The latest resume states approximately one month remaining in the notice period. Use the exact completed notice days confirmed by HR.
- The interviewer question mentions SAP, but the current resume does not name a client. Do not confirm a client identity from this resume alone; verify it separately before using a direct confirmation.
- The source material does not independently confirm whether TCS was the candidate's first employer. Confirm before using the direct “yes” answer.
- The resume confirms Bash/Python system-administration automation and cron/crontab, but does not identify a specific automation project, exact Python functions or measured time savings. Questions 7–11 deliberately avoid inventing those details; describe only a genuine script and outcome from your work.
- The resume supports Kubernetes workload and deployment support. Do not overstate this as independent ownership of the full Kubernetes platform.
- Database, Kubernetes, incident management, AWS networking, proxy and architecture answers are technical interview explanations. They are not claims that every scenario happened personally.
- The resume does not establish hands-on Squid Proxy experience. The answer is transparent about that.

## Official Technical References

- Kubernetes Deployments: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- Kubernetes StatefulSets: https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/
- Kubernetes Services: https://kubernetes.io/docs/concepts/services-networking/service/
- Kubernetes probes: https://kubernetes.io/docs/concepts/workloads/pods/probes/
- AWS Security Groups and Network ACLs: https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html
- AWS Reachability Analyzer: https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
