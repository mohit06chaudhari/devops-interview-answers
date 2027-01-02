# Interview Questions : Unidentified Company – DevOps / Cloud Support Interview

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

## Questions

1. Can you give me a quick introduction?
2. How many years of Kubernetes experience do you have?
3. Which platform have you used - AWS, Azure, GCP or on-premises?
4. Which team do you belong to, and what activities do you perform with respect to Kubernetes?
5. On a scale of five, how do you rate yourself in Kubernetes overall?
6. Have you onboarded applications onto Kubernetes?
7. Which frameworks are the applications using?
8. Who is responsible for building the artifact? Do you write Dockerfiles and dependencies, or do you assist developers?
9. Which Ingress controller do you use?
10. Ingress NGINX has been retired. What other option can you use?
11. Have you migrated from NGINX to Gateway API?
12. Are you migrating? What is the migration status?
13. How can you stop an application from randomly connecting to services in other namespaces? Which Kubernetes
object or policy would you use?
14. Are you aware of Kubernetes NetworkPolicy?
15. Which secrets-management tools are you using?
16. Suppose ten namespaces all need secrets configured. How would you manage that?
17. Which Docker base images have you used?
18. Which container registry do you use?
19. What are the security tools do you use for image scanning?
20. If you find vulnerabilities, what steps do you take?
21. Which CI/CD tools are you using?
22. Have you created GitHub Actions workflows?
23. Are the jobs using dynamic runners in Kubernetes, GitHub-hosted runners or dedicated self-hosted runners?
24. Have you troubleshot failed jobs in your present project?
25. How many clusters are you managing?
26. Have you heard of cluster-management tools? How do you access the clusters, and do you have a dashboard?
27. Have you heard of Rancher?
28. Are you comfortable working rotational shifts?
29. Which monitoring tools have you used?
30. Have you developed any dashboards?
31. Which AWS services have you managed or worked with?
32. What is the minimum number of subnets required to create an EKS cluster?
33. Are two subnets enough?
34. Are those subnets in the same Availability Zone or different Availability Zones?
35. The application is running in EKS and should be accessible from anywhere on the internet. Which service would you
use?
36. Would you use an NLB or an ALB?
37. If a GitHub Actions runner used to be a long-running VM but is now a dynamic Kubernetes Pod, how would you run
Terraform CLI, Docker CLI or Trivy?

---

## Interview Questions Category wise

### 1. Introduction and Kubernetes Experience
- Can you give me a quick introduction?
- How many years of Kubernetes experience do you have?
- Which platform have you used - AWS, Azure, GCP or on-premises?
- Which team do you belong to, and what activities do you perform with respect to Kubernetes?
- On a scale of five, how do you rate yourself in Kubernetes overall?
- Have you onboarded applications onto Kubernetes?
- Which frameworks are the applications using?
- Who is responsible for building the artifact? Do you write Dockerfiles and dependencies, or do you assist developers?

### 2. Ingress, Gateway API and Network Security
- Which Ingress controller do you use?
- Ingress NGINX has been retired. What other option can you use?
- Have you migrated from NGINX to Gateway API?
- Are you migrating? What is the migration status?
- How can you stop an application from randomly connecting to services in other namespaces? Which Kubernetes
object or policy would you use?
- Are you aware of Kubernetes NetworkPolicy?

### 3. Secrets, Containers and Image Security
- Which secrets-management tools are you using?
- Suppose ten namespaces all need secrets configured. How would you manage that?
- Which Docker base images have you used?
- Which container registry do you use?
- What are the security tools do you use for image scanning?
- If you find vulnerabilities, what steps do you take?

### 4. CI/CD and GitHub Actions
- Which CI/CD tools are you using?
- Have you created GitHub Actions workflows?
- Are the jobs using dynamic runners in Kubernetes, GitHub-hosted runners or dedicated self-hosted runners?
- Have you troubleshot failed jobs in your present project?
- If a GitHub Actions runner used to be a long-running VM but is now a dynamic Kubernetes Pod, how would you run
Terraform CLI, Docker CLI or Trivy?

### 5. Cluster Management, Shifts and Monitoring
- How many clusters are you managing?
- Have you heard of cluster-management tools? How do you access the clusters, and do you have a dashboard?
- Have you heard of Rancher?
- Are you comfortable working rotational shifts?
- Which monitoring tools have you used?
- Have you developed any dashboards?

### 6. AWS and EKS Networking
- Which AWS services have you managed or worked with?
- What is the minimum number of subnets required to create an EKS cluster?
- Are two subnets enough?
- Are those subnets in the same Availability Zone or different Availability Zones?
- The application is running in EKS and should be accessible from anywhere on the internet. Which service would you
use?
- Would you use an NLB or an ALB?

---

# Answers

## 1. Can you give me a quick introduction?

**Suggested answer:**

"I'm a DevOps Engineer with 5+ years of experience in AWS infrastructure management, enterprise Linux operations and production application delivery. I have been with Tata Consultancy Services (TCS) since April 2021 as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My work includes AWS infrastructure provisioning and operations using EC2, VPC, IAM, S3, EBS, EKS, ECS, Lambda, Route 53, Auto Scaling, load balancing and CloudWatch. I work with Terraform and CloudFormation for infrastructure provisioning; Git, Maven, Jenkins and GitLab CI/CD for build and deployment workflows; Docker, Kubernetes and Helm for application delivery; and CloudWatch, Prometheus, Grafana and Nagios for monitoring. I also use Python and Bash for operational automation and support production incidents, changes and releases with Development and QA teams. I hold RHCSA and Microsoft Azure Fundamentals certifications, and I cleared the AWS Certified Solutions Architect – Associate (SAA-C03) exam on 21 November 2026." My current project is in the banking domain, where secure and reliable delivery is important for customer/account services and transaction workflows. I focus on controlled changes, protection of sensitive data, clear audit trails and service availability.

**Keep in mind:** The resume confirms 5+ years overall experience. Do not describe all of those years as dedicated Kubernetes engineering experience.

## 2. How many years of Kubernetes experience do you have?

**Suggested answer:**

"I have over five years of overall cloud and DevOps experience, and Kubernetes has been part of my application operations work. My exposure includes EKS, GKE and Minikube, with Docker-based packaging, Kubernetes deployments, Helm releases and runtime troubleshooting.

My resume does not separate the exact number of Kubernetes-only years, so I would give the interviewer the precise duration based on the projects I personally worked on rather than count my full DevOps experience as Kubernetes experience."

**Important:** Confirm the actual Kubernetes start month and year from your project records before giving a numeric answer. Do not automatically answer "five years".

## 3. Which platform have you used - AWS, Azure, GCP or on-premises?

**Suggested answer:**

"My professional cloud operations experience is mainly on AWS. My resume also lists GCP, Azure and VMware in my technical skills, but it does not detail separate project responsibilities or durations for those platforms. My Kubernetes skills include EKS, GKE and Minikube."

**Interview point:** Be clear about the difference between production cloud work, platform exposure and lab practice.

## 4. Which team do you belong to, and what activities do you perform with respect to Kubernetes?

**Suggested answer:**

"I belong to the Cloud Infrastructure Operations team. From the Kubernetes side, I support application deployment and runtime operations. This includes working with Docker images, Kubernetes workloads, Helm charts, deployments and services, and troubleshooting deployment or application issues.

I also coordinate with Development and QA when an issue is related to the application build, configuration, deployment or runtime. My role is broader than Kubernetes alone; it also includes AWS infrastructure, Linux, monitoring, automation and production support."

**Good practical example:**

"If a deployment is not becoming ready, I check the Deployment and ReplicaSet, Pod events, container logs, image pull status, configuration, secrets, resource limits and readiness/liveness probes. I then coordinate with the application team if the issue is coming from the application itself."

Useful commands:

~~~bash
kubectl get pods -n <namespace>  # List the Kubernetes resource.
kubectl describe pod <pod-name> -n <namespace>  # Show detailed information and events.
kubectl logs <pod-name> -n <namespace>  # Read the application logs.
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp  # List the Kubernetes resource.
kubectl rollout status deployment/<deployment-name> -n <namespace>  # Check the deployment rollout.
~~~

## 5. On a scale of five, how do you rate yourself in Kubernetes overall?

**Suggested answer:**

"I would rate myself around 3 out of 5. I am comfortable with workload deployment and operational troubleshooting, including Pods, Deployments, Services, namespaces, Helm and basic application connectivity.

I am still strengthening deeper areas such as advanced cluster networking, policy enforcement, Gateway API and cluster-level internals. I prefer to give an honest rating rather than overstate my expertise."

**Why 3/5 is reasonable:** The resume supports workload operations and application delivery, but it does not establish advanced platform engineering ownership across cluster networking, security policy design or multi-cluster architecture.

## 6. Have you onboarded applications onto Kubernetes?

**Suggested answer:**

"Yes, I have worked on containerizing and deploying application workloads using Docker and Kubernetes, and supporting Helm-based releases. The application delivery work involves coordinating with developers, understanding the required configuration, preparing or validating deployment inputs, deploying the workload and checking its runtime health.

I also support troubleshooting when a Pod does not start, an image cannot be pulled, a Service cannot reach its Pods or the application fails its health checks."

A sensible onboarding sequence is:

1. Understand the application's port, runtime, configuration and dependencies.
2. Build and scan the container image.
3. Push the image to the approved registry.
4. Prepare Kubernetes Deployment, Service, ConfigMap and secret references.
5. Configure resource requests/limits and readiness/liveness probes.
6. Deploy through Helm or the approved release pipeline.
7. Validate rollout, logs, service connectivity and application health.

## 7. Which frameworks are the applications using?

**Suggested answer:**

"My resume identifies Java, Python and Node.js application build and deployment workflows. It does not name the exact application frameworks, so I would not guess Spring Boot, Django, Flask, Express or another framework unless that is the actual application.

From the DevOps side, I work with the build and deployment requirements supplied by the developers. For example, a Java application may use Maven to produce a JAR or WAR, while a Node.js or Python application has its own dependency and packaging process."

**Do not confuse languages with frameworks:** Java is a language; Spring Boot is a framework. Python is a language; Django and Flask are frameworks.

## 8. Who is responsible for building the artifact? Do you write Dockerfiles and dependencies, or do you assist developers?

**Suggested answer:**

"The application developers own the application code and its functional dependencies. I work with them on the delivery side. My CI/CD responsibilities include maintaining Jenkins and GitLab workflows, integrating Git and Maven builds, automated testing and deployment activities.

For container delivery, I work with the Docker packaging and Kubernetes deployment requirements. The exact ownership of each Dockerfile or dependency definition depends on the project: I coordinate with developers to confirm the runtime, startup command, ports and required packages, and make sure the image and deployment process follow the agreed standards."

A typical division of responsibility:

- **Developers:** Source code, application dependencies, unit tests and application startup requirements.
- **DevOps:** Build/deployment pipeline, container packaging standards, image publishing, Kubernetes manifests or Helm values, environment configuration and release automation.
- **Joint responsibility:** Troubleshooting build failures, container startup issues and production deployment problems.

Do not claim that you independently designed every application's Dockerfile if the work was shared with developers.

## 9. Which Ingress controller do you use?

**Suggested answer:**

"My resume confirms Kubernetes workload deployments on EKS and GKE, but it does not name the Ingress controller used in the project. I would not want to claim NGINX Ingress or another controller without confirming the actual implementation.

From an AWS EKS design perspective, one option is the AWS Load Balancer Controller. It can provision an ALB for Kubernetes Ingress resources, and current versions also support Gateway API resources. Other maintained options in the Kubernetes ecosystem include Envoy Gateway, Traefik and Kong, depending on the requirements."

**Technical distinction:** An Ingress resource is a Kubernetes API object. An Ingress controller watches that resource and implements the routing. Creating an Ingress object alone does not provide a working data plane.

## 10. Ingress NGINX has been retired. What other option can you use?

**Suggested answer:**

"Yes. The Kubernetes community announced the retirement of the community Ingress NGINX project, with maintenance ending in March 2026. Existing installations do not automatically stop working, but they no longer receive project bug fixes or security updates.

For a new or migrated AWS EKS environment, I would evaluate the AWS Load Balancer Controller with ALB and Gateway API support. Other options include Envoy Gateway, Traefik or Kong. The choice depends on features such as TLS termination, path and host routing, authentication, traffic splitting, observability and operational support."

**Important distinction:** The retirement announcement refers to the community Ingress NGINX project. It does not mean that every product containing the word "NGINX" was retired.

## 11. Have you migrated from NGINX to Gateway API?

**Suggested answer:**

"My resume does not document a completed migration from Ingress NGINX to Gateway API, so I would not claim that I have led or completed one. I understand the migration approach.

I would first inventory the existing Ingress resources, annotations, TLS settings, rewrites, authentication, timeouts and traffic rules. Then I would map those requirements to Gateway API resources such as GatewayClass, Gateway and HTTPRoute, validate controller support, test in a non-production environment and move traffic gradually with a rollback plan."

A practical migration sequence:

1. Inventory all Ingress objects and controller-specific annotations.
2. Identify the Gateway API implementation and supported features.
3. Create the GatewayClass and Gateway.
4. Create HTTPRoute resources and attach the required policies.
5. Test host/path matching, TLS, headers, authentication and health checks.
6. Run the new and old paths in parallel where possible.
7. Shift traffic gradually, monitor errors and latency, then remove the old controller after validation.

## 12. Are you migrating? What is the migration status?

**Suggested answer:**

"I cannot confirm an active migration status from my resume. I have not documented a project where I owned an Ingress NGINX-to-Gateway API migration. If the organization is planning one, I can contribute to the assessment, testing, deployment and operational validation based on the target controller and the migration plan."

**Interview rule:** Do not say "we are migrating" or give a percentage complete unless that is true for your current project.

## 13. How can you stop an application from randomly connecting to services in other namespaces? Which Kubernetes
object or policy would you use?

**Suggested answer:**

"I would use Kubernetes NetworkPolicy. I would start with a default-deny policy for the relevant namespace, then explicitly allow only the required traffic using namespaceSelector and podSelector rules.

For example, if the frontend in one namespace should talk only to the backend in another namespace, I would label the namespaces and Pods, then allow that specific source-to-destination path and port. I would also check whether the cluster's CNI plugin actually enforces NetworkPolicy."

Example policy to restrict ingress to backend Pods so only frontend Pods from a labelled namespace can connect on TCP port 8080:

~~~yaml
apiVersion: networking.k8s.io/v1 # Use the NetworkPolicy API.
kind: NetworkPolicy # Create a network policy.
metadata: # Set policy details.
  name: allow-frontend-only # Name the policy.
  namespace: backend # Protect backend Pods.
spec: # Set policy rules.
  podSelector: # Select the Pods to protect.
    matchLabels: # Match backend Pods by label.
      app: backend # Select backend Pods.
  policyTypes: # Choose traffic direction.
    - Ingress # Control incoming traffic.
  ingress: # List allowed sources.
    - from: # Allow traffic from one namespace.
        - namespaceSelector: # Select the source namespace.
            matchLabels: # Match its built-in name label.
              kubernetes.io/metadata.name: frontend # Allow only the frontend namespace.
      ports: # Set the allowed port.
        - protocol: TCP # Allow TCP traffic.
          port: 8080 # Allow the backend application port.
~~~

The frontend namespace is matched by Kubernetes' built-in kubernetes.io/metadata.name label. This example allows ingress from that namespace to backend Pods on TCP 8080. A separate default-deny policy may be required depending on the full policy design.

## 14. Are you aware of Kubernetes NetworkPolicy?

**Suggested answer:**

"Yes. NetworkPolicy is a Kubernetes networking resource used to control Layer 4 traffic to and from selected Pods. It supports ingress and egress rules using Pod selectors, namespace selectors and IP blocks.

By default, Pods are generally non-isolated for ingress and egress until policies select them. I would use a default-deny approach and then allow only the required application communication. I would also make sure the CNI plugin supports NetworkPolicy, because creating the YAML alone does not guarantee enforcement."

**Important points:**

- podSelector chooses the Pods to which the policy applies.
- namespaceSelector identifies source or destination namespaces.
- policyTypes specifies whether ingress, egress or both are controlled.
- A default-deny egress policy also blocks DNS unless DNS traffic is explicitly allowed.
- Standard NetworkPolicy is mainly for TCP, UDP and optionally SCTP; it is not a general-purpose Layer 7 firewall.

## 15. Which secrets-management tools are you using?

**Suggested answer:**

"My resume lists AWS Secrets Manager as part of my AWS security and access-management toolkit. It is used to store sensitive values such as database credentials, API keys and application secrets, rather than keeping them directly in source code or container images.

For Kubernetes, I would integrate an external secret store using a supported approach such as External Secrets Operator or the Secrets Store CSI Driver. I would also use IAM roles for workloads, least-privilege access, encryption with KMS and controlled rotation."

**Honesty point:** AWS Secrets Manager is listed in the resume. External Secrets Operator and Secrets Store CSI Driver are implementation options to understand; do not claim you have operated them in production unless you have.

## 16. Suppose ten namespaces all need secrets configured. How would you manage that?

**Suggested answer:**

"I would avoid manually creating and maintaining the same secret values in ten namespaces. I would keep the source of truth in AWS Secrets Manager and integrate Kubernetes with an external-secrets solution.

I would configure the required identity and permissions, then create namespace-scoped ExternalSecret resources that reference only the secrets needed by each application. I would keep access least-privileged, enable audit logging and rotation, and avoid storing plaintext secrets in Git."

**Example architecture:**

- AWS Secrets Manager stores the actual secret values.
- EKS workload identity, such as IRSA or EKS Pod Identity, grants the controller or workload limited AWS access.
- External Secrets Operator retrieves the approved values.
- Each namespace has its own ExternalSecret and resulting Kubernetes Secret.
- Kubernetes RBAC ensures that only the intended service accounts and users can read those secrets.

**Important:** A Kubernetes Secret is not automatically safe just because its value is Base64-encoded. Protect it with encryption at rest, RBAC and restricted access.

## 17. Which Docker base images have you used?

**Suggested answer:**

"My resume confirms Docker-based application packaging, but it does not list the exact base image names. I would not invent a list of images used in my project.

For a Java application, I would consider a supported JRE image such as Eclipse Temurin. For Python or Node.js, I would select a maintained official runtime image, preferably a slim variant where compatible. I would pin versions, use multi-stage builds, run as a non-root user and avoid unnecessary packages."

Examples to understand:

- Java runtime: eclipse-temurin:<supported-version>-jre
- Python runtime: python:<supported-version>-slim
- Node.js runtime: node:<supported-version>-slim
- Minimal runtime: a suitable distroless image, after validating the application's runtime needs.

**Interview point:** Alpine images are small, but their use of musl libc can create compatibility issues for some applications. Smallest is not always the safest or most compatible choice.

## 18. Which container registry do you use?

**Suggested answer:**

"My resume confirms secure Docker image registry workflows, but it does not name the registry used in the project. I would verify the actual project registry before naming it.

For an AWS EKS environment, Amazon ECR is a natural option because it integrates with AWS IAM and EKS image-pull permissions. I would use immutable or controlled image tags, restrict push and pull access, enable image scanning and retain the required image versions for rollback."

**Do not claim ECR as a past project fact unless you have confirmed that it was the registry you used.**

## 19. What are the security tools do you use for image scanning?

**Suggested answer:**

"My resume lists AWS security services such as IAM, KMS, GuardDuty, WAF and Security Hub, but it does not name a dedicated container image scanner. I would not claim Trivy, Snyk or another scanner as a tool I used unless I can give a real project example.

For a pipeline, I would consider Trivy for scanning the filesystem, dependencies and container images. If images are stored in ECR, I would also evaluate ECR basic scanning or enhanced scanning through Amazon Inspector."

**Difference:**

- **Trivy:** Can scan container images, filesystems, repositories and configuration for vulnerabilities and misconfigurations.
- **ECR basic scanning:** Identifies operating-system package vulnerabilities.
- **ECR enhanced scanning with Amazon Inspector:** Covers OS and supported programming-language package vulnerabilities, with scan-on-push or continuous scanning options.

## 20. If you find vulnerabilities, what steps do you take?

**Suggested answer:**

"First, I check the affected image, package, CVE, severity and whether the vulnerable component is actually present and used by the application. I then identify whether the fix is available in the base image or application dependency.

I coordinate with the developers, update the package or base image, rebuild the image and scan it again. I would block a release for critical findings according to the organization's policy, and handle exceptions through documented risk acceptance with an owner and expiry date. After approval, I deploy the new immutable image and validate the application."

**Practical flow:**

1. Identify the image digest, CVE, package, severity and fix version.
2. Check exploitability and runtime exposure; prioritize critical and high-risk issues.
3. Update the base image or vulnerable application dependency.
4. Rebuild the image instead of patching a running container manually.
5. Rescan and retain the scan result as pipeline evidence.
6. Block or approve deployment according to the security gate.
7. Deploy, validate and monitor; document any accepted exception.

## 21. Which CI/CD tools are you using?

**Suggested answer:**

"In my current role, I maintain Jenkins and GitLab delivery workflows using Git and Maven. These workflows include build, automated testing and deployment activities for Java, Python and Node.js applications across development, QA, staging and production.

My broader toolset also includes GitHub Actions and AWS CodePipeline. The exact tool depends on the application's repository and the delivery setup."

**Keep the distinction clear:** Your resume specifically describes Jenkins and GitLab delivery workflows in the role. GitHub Actions and AWS CodePipeline are also listed in your broader technical skills.

## 22. Have you created GitHub Actions workflows?

**Suggested answer:**

"GitHub Actions is part of my CI/CD toolkit, and I understand how to define workflows using YAML, trigger them on events such as pull requests or pushes, and run build, test, scan and deployment jobs.

My current role description specifically identifies Jenkins and GitLab delivery workflows. It does not give a detailed production GitHub Actions workflow example, so I would be clear about the exact workflow I personally created rather than overstate that experience."

**If asked to design one, explain this flow:**

push / pull request → checkout → set up runtime → install dependencies → build → unit tests → image build → image scan → publish → deploy → rollout validation

## 23. Are the jobs using dynamic runners in Kubernetes, GitHub-hosted runners or dedicated self-hosted runners?

**Suggested answer:**

"My resume does not specify the runner hosting model used by the project, so I would confirm that before saying GitHub-hosted, persistent self-hosted or Kubernetes-based dynamic runners.

From an architecture perspective, GitHub-hosted runners are managed by GitHub. Dedicated self-hosted runners are managed by the organization and may be long-running. For a Kubernetes-based design, Actions Runner Controller can create ephemeral runner Pods and scale them based on job demand. That gives each job a clean execution environment and avoids keeping idle runner VMs running."

**Security point:** Runner Pods should be isolated from production workloads, use short-lived credentials and be destroyed after the job. Workflows can execute repository code, so an untrusted pull request must not receive privileged secrets or production permissions.

## 24. Have you troubleshot failed jobs in your present project?

**Suggested answer:**

"Yes. My role includes troubleshooting build, integration and deployment failures in Jenkins and GitLab workflows. I start with the failed stage and its logs, then identify whether it is a source, dependency, test, credential, network, image-build or deployment issue.

For example, if a Maven build fails, I check the exact compilation or dependency-resolution error. If the build succeeds but deployment fails, I check the image tag, registry access, Kubernetes rollout, Pod events and application logs. I fix the root cause and rerun the pipeline rather than repeatedly retrying without understanding the issue."

A useful troubleshooting checklist:

- Check the failed job and the first meaningful error in the log.
- Verify repository checkout, branch, commit and permissions.
- Check runtime/tool versions and dependency repository access.
- Validate secrets, tokens and cloud permissions without printing secret values.
- Check runner CPU, memory, disk and network connectivity.
- For container jobs, check build context, Dockerfile, image tag and registry access.
- For Kubernetes deployment, check credentials, namespace, manifests, events and rollout status.

## 25. How many clusters are you managing?

**Suggested answer:**

"My resume lists Kubernetes exposure across EKS, GKE and Minikube, but it does not state the exact number of clusters under my management. I would rather give you the verified number from the current environment than quote an incorrect figure.

My responsibilities have included Kubernetes application deployment and runtime operations, along with cloud and production support."

**Before the interview:** Confirm the actual number of production, non-production and lab clusters you access. Do not count Minikube as a production cluster.

## 26. Have you heard of cluster-management tools? How do you access the clusters, and do you have a dashboard?

**Suggested answer:**

"Yes. I generally understand cluster access through the cloud provider's authentication and Kubernetes RBAC. For EKS, I can update the kubeconfig using the AWS CLI and access the cluster through kubectl. For GKE, the equivalent access flow uses the Google Cloud CLI.

For example, with EKS:

~~~bash
# Connect kubectl to the EKS cluster.
aws eks update-kubeconfig --region <region> --name <cluster-name> # Load cluster credentials.

# List available contexts.
kubectl config get-contexts # Show configured clusters.

# Select the required context.
kubectl config use-context <context-name> # Switch to that cluster.

# Check cluster nodes.
kubectl get nodes # List worker nodes.
~~~

For monitoring, I have worked with CloudWatch, Prometheus and Grafana dashboards. A management dashboard and an observability dashboard serve different purposes: a cluster-management tool controls access and cluster operations, while Grafana visualizes metrics and alerts."

**Tools to know:** Rancher, cloud-provider consoles, kubectl and other Kubernetes management interfaces. Your resume does not confirm Rancher as a tool used in your project.

## 27. Have you heard of Rancher?

**Suggested answer:**

"Yes. Rancher is a Kubernetes management platform used to manage multiple Kubernetes clusters through a centralized interface. It provides capabilities around cluster provisioning or importing, centralized access control, RBAC, cluster visibility and application operations.

I understand its purpose, but Rancher is not listed as a hands-on tool in my resume, so I would not say I have administered it in production."

## 28. Are you comfortable working rotational shifts?

**Suggested answer:**

"I understand that production and cloud support roles may require rotational shifts, handovers and incident coverage across time zones. I am open to discussing the shift pattern and expectations for this role. I would confirm any previous shift experience separately rather than add a detail that is not in my current resume."

## 29. Which monitoring tools have you used?

**Suggested answer:**

"I have worked with AWS CloudWatch, Prometheus, Grafana and Nagios. My broader monitoring toolkit also includes Splunk, Kibana and the DLM Dashboard.

I use monitoring to review infrastructure and application health, identify abnormal resource usage, check service availability and support incident investigation. I also correlate metrics, logs and recent changes instead of relying on a single alert."

**Examples:**

- **CloudWatch:** AWS metrics, logs, alarms and service visibility.
- **Prometheus:** Metrics collection and querying.
- **Grafana:** Dashboards and visualization of metrics.
- **Nagios:** Host and service health checks.
- **Splunk / Kibana:** Log search and analysis, depending on the configured data source.

## 30. Have you developed any dashboards?

**Suggested answer:**

"I have worked with monitoring dashboards using Grafana and the DLM Dashboard, along with CloudWatch and Prometheus metrics. My work includes configuring and using monitoring views to understand infrastructure and application health, and supporting alerting and incident diagnosis.

The resume confirms dashboard and monitoring work, but it does not describe a specific custom dashboard built entirely from scratch. I would explain the exact panels, queries and alerts I personally configured if asked."

**A useful dashboard example to explain:**

- CPU and memory utilization.
- Node and Pod health.
- Pod restarts and container availability.
- Request rate, error rate and latency, where application metrics are available.
- Disk and filesystem usage.
- Alert status and recent incident trends.

## 31. Which AWS services have you managed or worked with?

**Suggested answer:**

"My AWS experience includes EC2, VPC, IAM, Route 53, Lambda, ECS, EKS, Auto Scaling, ELB and ALB, S3, EBS, NAT instances and security groups. I have also worked with CloudWatch for monitoring, Secrets Manager and KMS for secrets and encryption, and security services such as GuardDuty, WAF and Security Hub.

My work covers compute, networking, storage, access management, Kubernetes application operations, monitoring and production support."

**Be ready to explain practical use cases:**

- **EC2:** Compute instances, patching, instance health and troubleshooting.
- **VPC:** Subnets, route tables, security groups and NAT connectivity.
- **IAM:** Roles, policies and least-privilege access.
- **EKS:** Managed Kubernetes control plane and application workload operations.
- **ELB / ALB:** Traffic distribution and application exposure.
- **S3 / EBS:** Object storage, block storage, backups and snapshots.
- **CloudWatch:** Metrics, logs and alarms.
- **Secrets Manager / KMS:** Secret storage, encryption and key management.

## 32. What is the minimum number of subnets required to create an EKS cluster?

**Suggested answer:**

"Amazon EKS requires at least two subnets, and those subnets must be in at least two different Availability Zones. Each selected subnet must have at least six IP addresses available for EKS, although AWS recommends at least sixteen available IP addresses per subnet.

For a resilient production design, I would also plan the cluster and worker-node networking across multiple Availability Zones and make sure there is enough IP capacity for nodes and Pods."

**Important distinction:** The minimum two-subnet requirement refers to the subnets selected for the EKS cluster. It does not mean that a production environment should run all its worker nodes in only those two subnets.

## 33. Are two subnets enough?

**Suggested answer:**

"Yes, two subnets can be enough to create an EKS cluster, provided they satisfy the subnet requirements and are located in different Availability Zones. I would check available IP addresses, route tables, network access and the intended placement of worker nodes and load balancers.

For a larger production environment, I may use additional subnets to separate public load-balancer subnets from private worker-node subnets and to provide more IP capacity."

## 34. Are those subnets in the same Availability Zone or different Availability Zones?

**Suggested answer:**

"They must be in different Availability Zones. EKS requires the selected cluster subnets to span at least two Availability Zones. That helps the managed control-plane networking operate across separate zones and supports a multi-AZ architecture."

## 35. The application is running in EKS and should be accessible from anywhere on the internet. Which service would you
use?

**Suggested answer:**

"For a public HTTP or HTTPS application, I would normally use an internet-facing Application Load Balancer. On EKS, I can use the AWS Load Balancer Controller with an Ingress resource or a supported Gateway API configuration to provision and manage the ALB.

I would place the load balancer in public subnets, keep application worker nodes and Pods in private subnets where possible, configure the required security groups, attach an ACM certificate for HTTPS and point Route 53 to the load balancer. I would also evaluate AWS WAF if application-layer protection is required."

**Traffic flow:**

Internet → Route 53 → Internet-facing ALB → EKS Service → Application Pods

A Kubernetes Service of type LoadBalancer with the AWS Load Balancer Controller generally provisions an NLB, so the choice of Kubernetes resource matters.

## 36. Would you use an NLB or an ALB?

**Suggested answer:**

"It depends on the protocol and routing requirement. For a web application using HTTP or HTTPS, I would generally choose an ALB because it works at Layer 7 and supports host-based and path-based routing, TLS termination and application-level routing features.

I would choose an NLB for Layer 4 traffic such as TCP or UDP, or when requirements include very high-performance network load balancing, static IP addresses or client source-IP preservation."

| Requirement | Typical choice |
|---|---|
| HTTP/HTTPS application routing | ALB |
| Host-based or path-based routing | ALB |
| TLS termination with application routing | ALB |
| TCP/UDP pass-through | NLB |
| Static IP requirement | NLB |
| Client source-IP preservation requirement | Often NLB, depending on target configuration |

## 37. If a GitHub Actions runner used to be a long-running VM but is now a dynamic Kubernetes Pod, how would you run Terraform CLI, Docker CLI or Trivy?

**Suggested answer:**

"I would create a controlled runner container image with the required tools and pinned versions, or use a job container that contains the tools required for that workflow. The Kubernetes-based runner would be created for the job and removed after completion.

For Terraform, I would include the Terraform CLI in the runner image, use a remote state backend with locking and authenticate to AWS using short-lived credentials through OIDC rather than static access keys.

For Docker builds, installing only the Docker CLI is not enough; the CLI also needs access to a build engine. I would use a controlled remote BuildKit service or a suitable rootless builder rather than automatically mount the host Docker socket into every runner.

For Trivy, I would include the pinned Trivy binary in the runner image or use a dedicated scan container. It can scan the source filesystem or a container image. I would publish the result as a workflow artifact and fail the job according to the vulnerability policy."

**Tool-by-tool design:**

| Tool | How to run it in a dynamic runner |
|---|---|
| Terraform CLI | Bake a pinned Terraform version into the runner image or use a dedicated Terraform container. Use remote state, state locking and short-lived cloud credentials. |
| Docker CLI | Include Docker CLI and Buildx, but provide a secure build engine such as remote BuildKit or an approved rootless builder. The CLI alone cannot build without a daemon or builder. |
| Trivy | Include a pinned Trivy version or run a dedicated Trivy container. Give it access to the source directory or image, and authenticate to the registry when scanning private images. |

**Kubernetes runner considerations:**

- Actions Runner Controller (ARC) can create and scale ephemeral runner Pods.
- Keep runner workloads isolated from production application workloads.
- Use a dedicated namespace, restrictive RBAC, resource requests/limits and network policies.
- Use short-lived credentials and grant only the permissions required by the workflow.
- Avoid mounting the host Docker socket unless there is a specifically approved and secured design.
- Capture runner and job logs before ephemeral Pods are removed.
- Pin runner image and tool versions so builds remain reproducible.

**A simple architecture:**

GitHub workflow → ARC runner scale set → ephemeral runner Pod → Terraform / BuildKit / Trivy → publish result → Pod removed

---

# Resume Alignment and Accuracy Notes

The candidate profile is aligned exclusively to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**: **DevOps Engineer** with 5+ years of experience; TCS (April 2021–Present) as an AWS Dev Operations Engineer in Cloud Infrastructure Operations; Pune, India; serving notice period with one month remaining; B.E. Mechanical Engineering, University of Mumbai, 2019; AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals. The resume supports AWS infrastructure operations, Terraform, CloudFormation, Ansible, Jenkins, GitLab CI/CD, Git/GitHub/GitHub Actions, Docker, Kubernetes (EKS, GKE, Minikube), Helm, monitoring, Python and Bash. V8 also documents ServiceNow platform development, AWS security patching and passwordless authentication using managed identities. Linux administration is a supporting skill, not the candidate’s primary job title. GCP is listed in the skills section, but the resume does not state GCP-only years or give detailed GCP project responsibilities. The resume does not name a client or a specific project. Do not claim tools, implementation details, project metrics or ownership that the resume does not support. Preserve each interviewer question exactly as provided.
# Technical References

1. Kubernetes – Ingress NGINX retirement announcement: https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/
2. Kubernetes – NetworkPolicy: https://kubernetes.io/docs/concepts/services-networking/network-policies/
3. Amazon EKS – VPC and subnet requirements: https://docs.aws.amazon.com/eks/latest/userguide/network-reqs.html
4. Amazon EKS – AWS Load Balancer Controller and Ingress / Gateway API: https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html
5. Amazon EKS – Load balancing best practices: https://docs.aws.amazon.com/eks/latest/best-practices/load-balancing.html
6. GitHub – Actions Runner Controller: https://docs.github.com/en/actions/concepts/runners/actions-runner-controller
7. GitHub – Deploying runner scale sets with Actions Runner Controller: https://docs.github.com/en/actions/how-tos/manage-runners/use-actions-runner-controller/deploy-runner-scale-sets
8. Amazon ECR – Image scanning: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html
9. Amazon Inspector – Scanning ECR container images: https://docs.aws.amazon.com/inspector/latest/user/scanning-ecr.html

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
