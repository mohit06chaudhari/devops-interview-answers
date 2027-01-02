# Interview Questions : Friend's DevOps Interview (Interviewer from Antino)

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

This guide preserves the questions from a friend's interview. It is not labelled as an interview the candidate personally attended. Candidate-specific answers below use the available cloud-support resume and clearly separate verified experience from the healthcare/API platform scenario in the questions.

## Questions

1. Briefly introduce yourself and describe your current projects, infrastructure and tools.
2. In your healthcare application, is the database SaaS-based or standalone?
3. In production on EKS or GKE, which database are you currently using?
4. The API communicates with the database and the DB credentials are highly sensitive. Where are you storing them,
and how are you making sure they are secure and used by the API?
5. How does AWS Certificate Manager secure database credentials?
6. Do you think base64 encoding is the right way to secure Kubernetes Secret data?
7. Apart from database credentials, what other security controls do you apply across the Kubernetes environment and
complete infrastructure against threats such as SQL injection and DDoS?
8. Do you also use Cloud Armor?
9. I have a GitHub repository containing Python, Node or Java code. Deploy the API into Kubernetes, secure it, expose it
externally so Postman receives HTTP 200, and optimise cost. How would you do it?
10. Can you perform the first deployment manually rather than starting with CI/CD?
11. How would you decide the node count, infrastructure, Kubernetes version, security controls and cost optimisation for
this deployment?
12. When exposing the application through ALB or NLB, are you changing the Kubernetes Service type from ClusterIP to
LoadBalancer?
13. What cloud load balancer will an Istio ingress gateway create?
14. If path-based routing requires ALB rather than NLB, how would you configure it?
15. I need a database deployed inside Kubernetes rather than outside the cluster. The API is in one namespace and the
database must be in another namespace. How would you deploy the database with persistent volumes and make sure
the API can communicate with it?
16. How would you deploy the database in its namespace?
17. How would you create the PV and PVC, and what do you know about static versus dynamic provisioning?
18. Can HPA scale an IOPS-heavy workload based on IOPS rather than CPU or memory? What workaround would you
use?
19. Have you heard of KEDA?
20. Do you know what a Pod Disruption Budget (PDB) is?
21. How is Jenkins configured, what does it do, what architecture is used, and where is it deployed?
22. Is Jenkins installed directly on a VM or running in a Docker container? Why?
23. If Jenkins is listening on port 8080, how have you exposed it to the external world? Have you worked with a reverse
proxy?
24. There are separate Jenkins pipelines for dev, stage and prod. How can you consolidate them into one pipeline that
supports existing and future branches?
25. Have you used parameterised Jenkins jobs? Which parameter type is suitable for a dynamic branch name?
26. If a Pod is down, how have you configured an alert to Slack, Teams or another communication channel?
27. Which tool delivers the monitoring alerts?
28. Where are Prometheus alert rules specified? Do you know PromQL?
29. What is kube-state-metrics, and how is it used with Prometheus alerts?
30. What exactly are you doing with Terraform? Have you worked with workspaces and reusable modules?
31. Have you configured remote-state locking?
32. Do you have any questions for the interviewer?

---

## Interview Questions Category wise

### 1. Candidate Profile, Database and Secrets
Questions 1–8.

### 2. Kubernetes API Deployment, Load Balancing and Storage
Questions 9–20.

### 3. Jenkins, CI/CD and Monitoring
Questions 21–29.

### 4. Terraform and Interview Closure
Questions 30–32.

---

# Answers

## 1. Briefly introduce yourself and describe your current projects, infrastructure and tools.

**Suggested answer:**

"I'm a DevOps Engineer with 5+ years of experience in AWS infrastructure management, enterprise Linux operations and production application delivery. I have been with Tata Consultancy Services (TCS) since April 2021 as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My work includes AWS infrastructure provisioning and operations using EC2, VPC, IAM, S3, EBS, EKS, ECS, Lambda, Route 53, Auto Scaling, load balancing and CloudWatch. I work with Terraform and CloudFormation for infrastructure provisioning; Git, Maven, Jenkins and GitLab CI/CD for build and deployment workflows; Docker, Kubernetes and Helm for application delivery; and CloudWatch, Prometheus, Grafana and Nagios for monitoring. I also use Python and Bash for operational automation and support production incidents, changes and releases with Development and QA teams. I hold RHCSA and Microsoft Azure Fundamentals certifications, and I cleared the AWS Certified Solutions Architect – Associate (SAA-C03) exam on 21 November 2026." My current project is in the banking domain, where secure and reliable delivery is important for customer/account services and transaction workflows. I focus on controlled changes, protection of sensitive data, clear audit trails and service availability.

**Accuracy note:** The resume does not identify a healthcare project or name a specific production application. Do not introduce the healthcare domain as your own project unless that is confirmed separately.

## 2. In your healthcare application, is the database SaaS-based or standalone?

**Suggested answer:**

"My resume does not identify a healthcare application or specify its database deployment model, so I would not confirm that this was my project. Architecturally, I would distinguish a managed database service from a self-managed standalone database.

A managed database service such as Amazon RDS or Cloud SQL is operated by the cloud provider for infrastructure tasks such as managed backups, patching options and high availability features, depending on the configuration. A standalone database is installed and operated by the team on a VM or inside Kubernetes, so the team owns more of the patching, backup, replication and recovery work."

**If the interviewer is asking about a hypothetical design:** I would normally prefer a managed database for production unless there is a clear requirement to run the database inside the cluster.

## 3. In production on EKS or GKE, which database are you currently using?

**Suggested answer:**

"My resume lists MySQL, PostgreSQL, MongoDB Atlas and Redis in my database and cache skills, but it does not specify which one is attached to a particular production EKS or GKE application. I would confirm the real application architecture before naming one.

For an application design, the database choice depends on the data model and workload. Relational transactional data may fit PostgreSQL or MySQL; document-oriented data may fit MongoDB; and Redis is commonly used as a cache or in-memory data store."

**Do not guess a database and present it as the current production project.**

## 4. The API communicates with the database and the DB credentials are highly sensitive. Where are you storing them,
and how are you making sure they are secure and used by the API?

**Suggested answer:**

"For an AWS environment, I would store the database credentials in AWS Secrets Manager rather than in the source code, Docker image or plain Kubernetes YAML. The application should access the secret at runtime through a least-privilege identity, such as an EKS workload identity mapped to an IAM role.

For Kubernetes integration, I can use External Secrets Operator or the Secrets Store CSI Driver to retrieve the secret and provide it to the Pod. I would enable encryption with KMS, restrict secret access through IAM and Kubernetes RBAC, rotate credentials, audit access and make sure logs never print the secret."

**Security flow:**

`AWS Secrets Manager → EKS workload identity / IAM role → secret integration → API Pod`

The API should receive only the secret it needs. It should not use a broad AWS role that can read every secret in the account.

## 5. How does AWS Certificate Manager secure database credentials?

**Suggested answer:**

"AWS Certificate Manager does not store or secure database passwords. ACM manages TLS certificates that help encrypt connections between clients and supported endpoints. It can be used to secure HTTPS at an Application Load Balancer or other supported AWS integrations.

Database credentials should be stored in a secret-management service such as AWS Secrets Manager. For database transport security, I would configure TLS and validate the database server certificate using the appropriate trust chain. These are two separate controls: ACM manages certificates, while Secrets Manager manages secret values."

**Remember:** A TLS certificate is not the database username or password.

## 6. Do you think base64 encoding is the right way to secure Kubernetes Secret data?

**Suggested answer:**

"No. Base64 is an encoding format, not encryption. Anyone who can read the encoded value can decode it.

Kubernetes Secrets should be protected using encryption at rest for the cluster's data store, strict RBAC, namespace isolation and restricted service-account access. I would avoid committing secret values to Git and use an external secret manager such as AWS Secrets Manager for the source of truth. I would also rotate credentials and audit access."

**Interview point:** Base64 only changes the representation of the value. It does not provide confidentiality.

## 7. Apart from database credentials, what other security controls do you apply across the Kubernetes environment and
complete infrastructure against threats such as SQL injection and DDoS?

**Suggested answer:**

"My resume confirms AWS security and access-management work with IAM, least privilege, MFA, KMS, GuardDuty, WAF, Security Hub and S3 access controls. It also lists Docker and Kubernetes deployment support.

At the application layer, developers should use parameterized queries, input validation and safe error handling to reduce SQL injection risk. At the edge, I have worked with AWS WAF as part of the cloud security controls.

For Kubernetes, I would recommend RBAC, least-privilege service accounts, NetworkPolicies, non-root containers, image scanning, resource limits and secure secret handling. These are sound cluster-hardening controls, but I would distinguish this design knowledge from controls I have personally configured. For DDoS, I would consider AWS Shield and WAF protections, load balancing and capacity planning."

**Separate the threats:**
- SQL injection: primarily addressed in application code and database permissions; WAF rules provide an additional layer.
- DDoS: edge protections such as AWS Shield and WAF rate-based rules, load balancing and capacity planning.
- Lateral movement: Kubernetes NetworkPolicy, IAM least privilege and segmentation.
- Compromised image: trusted base images, image scanning, signature/approval controls and runtime restrictions.
- Credential theft: external secret storage, short-lived identity and audit logs.

## 8. Do you also use Cloud Armor?

**Suggested answer:**

"Cloud Armor is Google Cloud's edge security service for protecting applications behind supported load balancers. It provides WAF capabilities, access-control policies and DDoS protection features.

My resume confirms GCP exposure, but it does not specifically list Cloud Armor as a tool I have administered. I understand its purpose. In AWS, the comparable service I would discuss is AWS WAF, with AWS Shield for DDoS protection."

**Do not say you actively use Cloud Armor unless you can describe the policy, backend service and rule you configured.**

## 9. I have a GitHub repository containing Python, Node or Java code. Deploy the API into Kubernetes, secure it, expose it
externally so Postman receives HTTP 200, and optimise cost. How would you do it?

**Suggested answer:**

"First, I would inspect the repository to understand the application language, build command, port, health endpoint, environment variables and dependencies. I would build a Docker image, run the tests and scan it. Then I would push an immutable image tag to the approved registry.

In Kubernetes, I would create a dedicated namespace, configure non-sensitive settings through ConfigMaps and credentials through an external secret manager, deploy multiple replicas with resource requests and limits, and define readiness and liveness probes. I would expose Pods internally through a ClusterIP Service and use an approved Ingress or Gateway configuration for external HTTPS traffic.

After deployment, I would test the public endpoint with Postman or curl, verify the expected HTTP 200 response, inspect logs and metrics, and confirm that the load balancer health checks are passing. For cost, I would right-size resource requests, use autoscaling, avoid idle replicas and choose an appropriate node capacity strategy."

**Deployment sequence:**
1. Review repository and identify runtime, build process, port and health endpoint.
2. Build and test the application package.
3. Build a container image using a maintained base image and non-root user.
4. Scan the image and push it using an immutable tag.
5. Create namespace, ConfigMap, secret references, Deployment and Service.
6. Add readiness/liveness probes, resource requests/limits and security context.
7. Expose via ALB Ingress or another approved gateway.
8. Configure TLS, WAF/rate limit and NetworkPolicy as required.
9. Test DNS, TLS, HTTP response, logs and metrics.
10. Add CI/CD after the first validated deployment and use the same immutable image artifact.

**Example validation:**

~~~bash
kubectl get pods -n app  # List the Kubernetes resource.
kubectl get svc,ingress -n app  # List the Kubernetes resource.
kubectl rollout status deployment/api -n app  # Check the deployment status.
kubectl logs deployment/api -n app  # Read the container logs.
curl -i https://api.example.com/health  # Test the HTTP endpoint.
~~~

A successful Postman test should validate the real API endpoint, not only the Kubernetes Pod status.

## 10. Can you perform the first deployment manually rather than starting with CI/CD?

**Suggested answer:**

"Yes. For an initial controlled deployment, I can build and push the image manually, create the namespace and configuration, apply the Kubernetes manifests and validate the endpoint. I would still keep the steps documented and use an approved identity and registry.

Once the deployment is proven, I would move those same steps into a CI/CD pipeline so future builds and releases are repeatable. I would not treat manual deployment as the long-term production process."

**Manual first deployment outline:**

~~~bash
git clone <repository-url>  # Run the Git command.
cd <repository>  # Move into the cloned repository folder.
docker build -t <registry>/api:<commit-id> .  # Run the Docker command.
docker push <registry>/api:<commit-id>  # Run the Docker command.

kubectl create namespace app  # Create a separate namespace for the application.
kubectl apply -f deployment.yaml  # Apply the Kubernetes configuration.
kubectl apply -f service.yaml  # Apply the Kubernetes configuration.
kubectl apply -f ingress.yaml  # Apply the Kubernetes configuration.

kubectl rollout status deployment/api -n app  # Check the deployment status.
kubectl get pods,svc,ingress -n app  # List the Kubernetes resource.
~~~

Credentials should be supplied through the approved login or secret mechanism; do not place registry passwords in shell history.

## 11. How would you decide the node count, infrastructure, Kubernetes version, security controls and cost optimisation for
this deployment?

**Suggested answer:**

"I would not choose a fixed node count without workload information. I first collect expected traffic, replica count, CPU and memory requests, storage needs, availability target, deployment pattern and any GPU or architecture requirements.

For production, I would spread worker capacity across multiple Availability Zones and ensure there is enough capacity to tolerate a node or zone disruption. I would choose a Kubernetes version supported by the provider and organization, use a tested upgrade path, and keep control-plane and node versions aligned with the support policy.

For security, I would use private worker nodes where possible, least-privilege IAM, workload identity, RBAC, NetworkPolicies, secret management, image scanning and encryption. For cost, I would right-size requests, use HPA and node autoscaling, use Spot capacity only for interruption-tolerant workloads, and scale non-production environments down when unused."

**Sizing inputs:**
- Peak and average requests per second.
- CPU and memory requests per Pod.
- Number of replicas and rollout surge capacity.
- Availability Zones and failure tolerance.
- Pod IP and subnet capacity.
- Storage and network throughput.
- Autoscaling range and expected growth.

**Avoid:** Picking an arbitrary number of nodes without load and resource data.

## 12. When exposing the application through ALB or NLB, are you changing the Kubernetes Service type from ClusterIP to LoadBalancer?

**Suggested answer:**

"Not necessarily. For an ALB, the common EKS design is an Ingress resource managed by the AWS Load Balancer Controller, with the backend Kubernetes Service remaining ClusterIP. The controller provisions the ALB and routes traffic to the Service or directly to Pods, depending on target mode.

For an NLB, a common design is a Kubernetes Service of type LoadBalancer, which asks the cloud integration or AWS Load Balancer Controller to provision the network load balancer. So I choose the Kubernetes resource based on the target load balancer and controller configuration."

**Quick distinction:**
- ALB: usually Ingress / supported Gateway API route; backend Service can remain ClusterIP.
- NLB: often Service type LoadBalancer.
- ClusterIP is an internal service endpoint; it can still be used behind an Ingress or gateway.

## 13. What cloud load balancer will an Istio ingress gateway create?

**Suggested answer:**

"In a typical AWS EKS setup, the Istio ingress gateway Service is exposed as type LoadBalancer. The AWS cloud integration commonly provisions a Network Load Balancer for that Service by default, subject to the annotations and controller configuration.

Istio then handles HTTP routing at the gateway layer. The exact cloud load balancer depends on the cloud provider and how the Service is annotated and provisioned."

**Important:** The answer is not universal across clouds. On AWS, check the Service annotations and actual provisioning controller rather than assume every Istio gateway always creates the same load balancer.

## 14. If path-based routing requires ALB rather than NLB, how would you configure it?

**Suggested answer:**

"I would use the AWS Load Balancer Controller with an Ingress resource and define host-based or path-based rules that route to the appropriate Kubernetes Services. The ALB works at Layer 7, so it can inspect HTTP host and path information. An NLB operates at Layer 4 and does not provide native HTTP path-based routing.

For example, I can route /api to the API Service and /web to the frontend Service. The backend Services can remain ClusterIP, and I would configure HTTPS, health checks, target type and security groups."

**Example Ingress:**

~~~yaml
# Route banking API paths through an AWS Application Load Balancer.
apiVersion: networking.k8s.io/v1 # Use the Ingress API.
kind: Ingress # Create an Ingress.
metadata: # Set Ingress details.
  name: banking-ingress # Name the Ingress.
  namespace: banking # Keep the route in the banking namespace.
  annotations: # Configure the AWS load balancer.
    alb.ingress.kubernetes.io/scheme: internet-facing # Create a public ALB.
    alb.ingress.kubernetes.io/target-type: ip # Send traffic to Pod IPs.
spec: # Define the routing rules.
  ingressClassName: alb # Use the AWS Load Balancer Controller.
  rules: # Start the host rules.
    - host: api.bank.example # Match the banking API host.
      http: # Use HTTP routing.
        paths: # Define API paths.
          - path: /payments # Route payment requests.
            pathType: Prefix # Match this path and child paths.
            backend: # Define the backend.
              service: # Select a Kubernetes Service.
                name: payment-service # Send traffic to payment Pods.
                port: # Set the Service port.
                  number: 80 # Connect to Service port 80.
~~~

In a current cluster, I would follow the installed controller's recommended IngressClass configuration and annotation format, and add TLS and health-check settings required by the application.

## 15. I need a database deployed inside Kubernetes rather than outside the cluster. The API is in one namespace and the
database must be in another namespace. How would you deploy the database with persistent volumes and make sure
the API can communicate with it?

**Suggested answer:**

"First, I would confirm why the database must run inside Kubernetes, because for many production applications a managed database is simpler to operate and recover. If the requirement is to run it inside the cluster, I would deploy it in a separate database namespace using a StatefulSet or a database operator, with persistent storage from a StorageClass and PVC.

I would expose it through a Kubernetes Service, preferably a headless Service if stable Pod identity is required. The API in its own namespace can connect using the database Service DNS name. I would apply a NetworkPolicy that allows only the API Pods to reach the database port, store credentials in a secret manager, and configure backups, replication, monitoring and recovery."

**Example DNS name:**

`postgres.database.svc.cluster.local`

**Important controls:**
- StatefulSet or database operator for stable identity.
- PersistentVolumeClaim backed by a reliable CSI StorageClass.
- Anti-affinity or topology spread for replica placement.
- Database backups and tested restore process.
- TLS and strong database authentication.
- NetworkPolicy to restrict access from the API namespace.
- Resource requests/limits and storage performance monitoring.

## 16. How would you deploy the database in its namespace?

**Suggested answer:**

"I would create a dedicated namespace, choose a supported database operator or Helm chart, create a StorageClass and PVC, and deploy the database as a StatefulSet if the operator does not manage it. I would expose it using an internal Service and store the credentials outside the image and source code.

I would configure probes carefully, resource requests and limits, storage capacity, backup schedules, anti-affinity and monitoring. For production, I would avoid a single-replica database unless the availability and recovery requirements explicitly allow it."

**High-level objects:** Namespace, StorageClass, PVC, StatefulSet or operator custom resource, Service, Secret reference, NetworkPolicy, backup configuration and monitoring.

## 17. How would you create the PV and PVC, and what do you know about static versus dynamic provisioning?

**Suggested answer:**

"A PersistentVolume represents storage available to the cluster, and a PersistentVolumeClaim is a workload's request for that storage.

With static provisioning, an administrator creates the PV in advance and the PVC binds to a matching volume. With dynamic provisioning, the PVC requests a StorageClass, and the CSI provisioner creates the underlying storage automatically.

On EKS, for example, a StorageClass can use the EBS CSI driver to dynamically provision an EBS volume when a PVC is created. I would select the correct access mode, volume type, size, topology and reclaim policy."

**Simple dynamic PVC example:**

~~~yaml
apiVersion: v1 # Use the core Kubernetes API.
kind: PersistentVolumeClaim # Request persistent storage.
metadata: # Set the claim details.
  name: database-data # Name the storage claim.
  namespace: database # Keep it in the database namespace.
spec: # Define the storage request.
  accessModes: # Choose the access mode.
    - ReadWriteOnce # Mount read/write from one node.
  storageClassName: gp3 # Use the AWS EBS gp3 StorageClass.
  resources: # Define the requested capacity.
    requests: # Set the minimum storage size.
      storage: 20Gi # Request 20 GiB of storage.
~~~

The StorageClass must exist and its CSI driver must be installed. EBS volumes are normally zonal, so the Pod and volume topology must be compatible.

## 18. Can HPA scale an IOPS-heavy workload based on IOPS rather than CPU or memory? What workaround would you
use?

**Suggested answer:**

"Not directly through the built-in CPU and memory metrics. HPA can scale using custom or external metrics if those metrics are made available through the Kubernetes metrics APIs.

For an IOPS-heavy workload, I could collect an appropriate storage metric from CloudWatch or Prometheus, expose it through a custom or external metrics adapter, and configure HPA to use it. KEDA can also scale based on supported external metrics. I would validate that the metric maps meaningfully to workload demand, because storage IOPS are often volume-level metrics and may not directly tell me how many application Pods are required."

**Practical consideration:** For databases, scaling the number of replicas based on IOPS may not be a safe or useful action. For queue-driven applications, queue depth or message lag can be a better scaling signal.

## 19. Have you heard of KEDA?

**Suggested answer:**

"Yes. KEDA stands for Kubernetes-based Event Driven Autoscaling. It extends Kubernetes autoscaling by allowing workloads to scale based on event sources such as queue length, streaming lag, metrics or other supported triggers.

KEDA uses a ScaledObject for Deployments and similar workloads, and a ScaledJob for job-based workloads. It can scale a workload down to zero when the trigger and configuration allow it, then scale it up when events arrive."

**Example use case:** Scale a message-processing Deployment based on the number of pending messages in an approved queue.

## 20. Do you know what a Pod Disruption Budget (PDB) is?

**Suggested answer:**

"A PodDisruptionBudget defines how many replicas of an application must remain available during voluntary disruptions, such as a node drain or a cluster maintenance operation.

For example, if I have four replicas, I can set a minimum of three available. Kubernetes then limits voluntary evictions that would violate that budget. A PDB does not protect against every involuntary failure, such as a node crash, and it does not replace multiple replicas or application-level high availability."

**Example:**

~~~yaml
apiVersion: policy/v1  # Use the Kubernetes API for disruption budgets.
kind: PodDisruptionBudget  # Limit voluntary Pod evictions.
metadata:  # Set the disruption budget details.
  name: payment-api-pdb  # Name the payment API budget.
  namespace: banking  # Keep it in the banking namespace.
spec:  # Set the minimum availability rule.
  minAvailable: 3  # Keep at least three Pods available during planned maintenance.
  selector:  # Choose which Pods this budget protects.
    matchLabels:  # Match Pods using their labels.
      app: payment-api  # Protect the payment API Pods.
~~~

The selector must match the application Pods, and the replica count must make the budget achievable.

## 21. How is Jenkins configured, what does it do, what architecture is used, and where is it deployed?

**Suggested answer:**

"Jenkins is an automation server used to orchestrate CI/CD pipelines. A typical architecture has a Jenkins controller that manages configuration, jobs, credentials and pipeline scheduling, while one or more agents execute the actual build and deployment steps.

The controller can be deployed on a VM or in Kubernetes, depending on the organization's operating model. Agents can be static VMs, containers or ephemeral Kubernetes Pods. For a production setup, I would use persistent storage for Jenkins home, backups, controlled plugin versions, access control, HTTPS, monitoring and separate build agents."

**Typical flow:**

`Developer commit → Webhook → Jenkins controller → Agent executes pipeline → Build/test/scan → Artifact registry → Deployment`

The resume confirms Jenkins delivery workflows, but it does not specify the exact Jenkins hosting architecture in the current project.

## 22. Is Jenkins installed directly on a VM or running in a Docker container? Why?

**Suggested answer:**

"Both models are possible. Running Jenkins on a VM gives direct control over the operating system and storage, while running Jenkins in a container makes the controller environment more portable and easier to recreate.

The important point is to keep Jenkins home on persistent storage and back it up, pin the Jenkins and plugin versions, secure the controller and keep build execution on separate agents. For a Kubernetes deployment, I would use persistent storage and an approved Helm or operator-based deployment approach rather than treat the controller as a disposable Pod."

**Resume alignment:** The resume confirms Jenkins use but does not specify whether the controller is installed on a VM or in Docker/Kubernetes. Confirm the actual project setup before answering about your environment.

## 23. If Jenkins is listening on port 8080, how have you exposed it to the external world? Have you worked with a reverse
proxy?

**Suggested answer:**

"I would not expose Jenkins port 8080 directly to the public internet. I would keep Jenkins on a private network and expose it through a reverse proxy or load balancer that listens on HTTPS port 443.

For example, an NGINX reverse proxy or an approved ALB can terminate TLS and forward traffic to Jenkins on its internal port. I would restrict access using VPN, source IP allow-lists or identity-aware access, configure the correct proxy headers and validate WebSocket support if required by the Jenkins configuration."

**Traffic flow:**

`User → HTTPS 443 → reverse proxy / load balancer → Jenkins internal port 8080`

Use security groups and firewall rules so only the proxy can reach the Jenkins backend.

## 24. There are separate Jenkins pipelines for dev, stage and prod. How can you consolidate them into one pipeline that
supports existing and future branches?

**Suggested answer:**

"I would create one Jenkinsfile and move common logic into reusable functions or a Jenkins Shared Library. The pipeline can use branch conditions and parameterized environment configuration to decide whether to run development, staging or production stages.

I would keep environment-specific values in configuration, not copy-paste separate pipeline files. Production deployment should have a manual approval gate and separate credentials. I would use a Multibranch Pipeline so Jenkins discovers existing and future branches automatically."

**Design:**
- Common stages: checkout, build, unit test, scan, package and publish.
- Development: deploy automatically from approved development branches.
- Staging: deploy after merge or release-candidate checks.
- Production: deploy only from a protected release branch or tag, with approval.
- Reusable library: common build, scan and deploy steps.
- Separate credentials and RBAC per environment.

## 25. Have you used parameterised Jenkins jobs? Which parameter type is suitable for a dynamic branch name?

**Suggested answer:**

"For a fixed list of environments, a Choice parameter is suitable. For a branch name that must be selected dynamically from a Git repository, the Git Parameter plugin can populate the available branches and tags. A simple String parameter is also possible when the user is expected to enter a branch manually, but it does not validate the branch list by itself.

For a multibranch pipeline, Jenkins can discover branches automatically, so a separate branch parameter may not be necessary."

**Examples:**
- Choice Parameter: dev, stage or prod.
- Git Parameter: dynamic branches or tags from the repository.
- String Parameter: free-text branch name, with validation in the pipeline.

## 26. If a Pod is down, how have you configured an alert to Slack, Teams or another communication channel?

**Suggested answer:**

"I would use Prometheus to evaluate Kubernetes health metrics, with kube-state-metrics providing workload and object state. An alert rule can fire when an expected Pod is not ready or when a Deployment has fewer available replicas than desired. Prometheus sends firing alerts to Alertmanager, which routes notifications to Slack, Teams through an approved webhook or another incident channel.

I would include useful labels such as cluster, namespace, workload and severity, and the alert would link to the runbook or dashboard. I would tune the duration so short Pod restarts do not create unnecessary noise."

**Example PromQL idea:**

~~~promql
kube_deployment_status_replicas_available < kube_deployment_spec_replicas  # Alert when fewer Pods are available than requested.
~~~

The actual query should include the correct labels and grouping so it compares matching Deployment series.

## 27. Which tool delivers the monitoring alerts?

**Suggested answer:**

"In a Prometheus-based setup, Prometheus evaluates the alerting rules and sends firing alerts to Alertmanager. Alertmanager handles grouping, deduplication, silencing, inhibition and routing to receivers such as email, Slack, PagerDuty or webhook integrations.

Grafana Alerting is another option when alerts are managed through Grafana. I would distinguish the rule evaluator from the notification router."

## 28. Where are Prometheus alert rules specified? Do you know PromQL?

**Suggested answer:**

"Prometheus alert rules are usually defined in YAML rule files and loaded by Prometheus through its configuration. In a Kubernetes environment using the Prometheus Operator, teams often define them through PrometheusRule custom resources.

PromQL is Prometheus Query Language. It is used to select and calculate metrics over time, and alert rules use PromQL expressions to decide when an alert should fire."

**Simple rule example:**

~~~yaml
groups:  # Start the alert rule groups.
  - name: workload-alerts  # Group alerts about application workloads.
    rules:  # List the alert conditions.
      - alert: DeploymentReplicasUnavailable  # Name the alert for missing replicas.
        expr: kube_deployment_status_replicas_available < kube_deployment_spec_replicas  # Fire when available replicas are below desired replicas.
        for: 5m  # Wait five minutes before firing the alert.
        labels:  # Add labels for alert routing.
          severity: warning  # Mark this as a warning.
        annotations:  # Add a readable alert description.
          summary: "Deployment has unavailable replicas"  # Explain the problem to the support team.
~~~

The metric labels and query grouping should be adjusted to the actual cluster and monitoring labels.

## 29. What is kube-state-metrics, and how is it used with Prometheus alerts?

**Suggested answer:**

"kube-state-metrics is a service that listens to the Kubernetes API and exposes metrics about the state of Kubernetes objects. Examples include Pod phase, Deployment desired and available replicas, node conditions, Job status and PersistentVolumeClaim state.

Prometheus scrapes those metrics, and alert rules use PromQL to detect conditions such as unavailable replicas, Pods stuck in a pending state or failed Jobs. It complements node and container resource metrics; it does not replace kubelet or cAdvisor metrics."

**Example signals:**
- Deployment desired replicas vs available replicas.
- Pod phase and container status.
- Node readiness conditions.
- PVC pending or capacity-related state.
- Job failure or completion status.

## 30. What exactly are you doing with Terraform? Have you worked with workspaces and reusable modules?

**Suggested answer:**

"My resume confirms Terraform use for AWS infrastructure provisioning, alongside CloudFormation and Ansible. I use Infrastructure as Code to define and review infrastructure changes instead of relying only on manual console changes.

Reusable modules allow teams to standardize resources such as VPCs, security groups and compute components. Workspaces provide separate state instances for the same configuration, but I would use separate backend keys or stronger environment isolation when production needs different access boundaries. I would only claim a specific workspace or module implementation if I can explain the actual module and how it was consumed."

**Example module layout:**

~~~text
terraform/
  modules/
    vpc/
    security-group/
    compute/
  environments/
    dev/
    stage/
    prod/
~~~

## 31. Have you configured remote-state locking?

**Suggested answer:**

"My Terraform workflow uses remote state as the recommended approach for team collaboration. For AWS, I would use an S3 backend with bucket versioning, encryption, restrictive IAM access and state locking using the S3 backend's supported lock-file mechanism.

Locking prevents two Terraform operations from writing the same state at the same time. I would make sure the pipeline initializes the same backend consistently, and I would not disable locking to bypass a lock error without first verifying whether another operation is running."

**Important controls:** S3 versioning, encryption, least-privilege access, lock file, audit logs and a recovery process.

## 32. Do you have any questions for the interviewer?

**Suggested answer:**

"Yes, I have a few questions:

1. What does the current platform architecture look like, and is it mainly AWS, GCP or a hybrid environment?
2. What are the main responsibilities of this role during the first three months?
3. Which CI/CD, Kubernetes, monitoring and Infrastructure as Code tools does the team use most?
4. What are the biggest reliability or delivery challenges the team is currently trying to solve?
5. How is the team structured, and how does DevOps work with Development, Security and Operations?"

Choose two or three questions based on the time available. Do not ask all five if the interviewer is short on time.

---

# Resume Alignment and Accuracy Notes

The candidate profile is aligned exclusively to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**: **DevOps Engineer** with 5+ years of experience; TCS (April 2021–Present) as an AWS Dev Operations Engineer in Cloud Infrastructure Operations; Pune, India; serving notice period with one month remaining; B.E. Mechanical Engineering, University of Mumbai, 2019; AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals. The resume supports AWS infrastructure operations, Terraform, CloudFormation, Ansible, Jenkins, GitLab CI/CD, Git/GitHub/GitHub Actions, Docker, Kubernetes (EKS, GKE, Minikube), Helm, monitoring, Python and Bash. V8 also documents ServiceNow platform development, AWS security patching and passwordless authentication using managed identities. Linux administration is a supporting skill, not the candidate’s primary job title. GCP is listed in the skills section, but the resume does not state GCP-only years or give detailed GCP project responsibilities. The resume does not name a client or a specific project. Do not claim tools, implementation details, project metrics or ownership that the resume does not support. Preserve each interviewer question exactly as provided.
# Technical References

1. AWS Secrets Manager best practices: https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html
2. AWS Certificate Manager: https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html
3. Kubernetes Secrets: https://kubernetes.io/docs/concepts/configuration/secret/
4. Kubernetes NetworkPolicy: https://kubernetes.io/docs/concepts/services-networking/network-policies/
5. AWS Load Balancer Controller: https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html
6. Istio ingress gateway: https://istio.io/latest/docs/tasks/traffic-management/ingress/ingress-control/
7. Kubernetes Persistent Volumes: https://kubernetes.io/docs/concepts/storage/persistent-volumes/
8. Kubernetes HPA: https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
9. KEDA documentation: https://keda.sh/docs/latest/
10. Kubernetes Pod Disruption Budgets: https://kubernetes.io/docs/concepts/workloads/pods/disruptions/
11. Prometheus alerting rules: https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/
12. Prometheus query language: https://prometheus.io/docs/prometheus/latest/querying/basics/
13. kube-state-metrics: https://github.com/kubernetes/kube-state-metrics
14. Jenkins Pipeline Shared Libraries: https://www.jenkins.io/doc/book/pipeline/shared-libraries/
15. Jenkins Pipeline credentials binding: https://www.jenkins.io/doc/pipeline/steps/credentials-binding/
16. Terraform S3 backend and state locking: https://developer.hashicorp.com/terraform/language/backend/s3

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
